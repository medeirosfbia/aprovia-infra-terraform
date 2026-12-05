# AprovIA — Infraestrutura (Terraform)

Infraestrutura do AprovIA na Azure, descrita em Terraform: rede e VM da API Python, Container App da API Java,
PostgreSQL, Storage (Blob e filas), Function App, monitoramento, backup, agendamento da VM e orçamento. Este README
também traz o passo a passo para subir o ambiente do zero.

## Arquitetura

| Componente | Repositório | Onde roda | Como é publicado |
| --- | --- | --- | --- |
| App mobile e front-end web | `aprovia-reactnative` | Android (APK) e Vercel | EAS Build / import do repositório na Vercel |
| API Java (usuários, login, fotos) | `manager_back` | Azure Container Apps | GitHub Actions publica a imagem no GHCR; o Terraform cria o Container App |
| API Python (chat, provas, materiais, dashboard) + Ollama | `python_ProjetoIA_BackEnd` | VM Linux na Azure | Terraform cria a VM; o cloud-init clona a `main` e instala tudo |
| Consumidores das filas e rotinas agendadas | `aprovia_consumers_messaging` | Azure Function App | `func azure functionapp publish` |
| PostgreSQL, Storage, monitoramento, backup, orçamento | este | Azure | Terraform |
| MongoDB | — | MongoDB Atlas | Painel do Atlas |

URLs de produção:

| Serviço | URL |
| --- | --- |
| Front-end web | https://aprovia.vercel.app/login |
| API Java (`terraform output api_java_url`) | https://ca-aprovia-java.whitedesert-5854faf6.eastus.azurecontainerapps.io |
| API Python (`terraform output api_python_url`) | https://aprovia-api-p6ggb.eastus.cloudapp.azure.com |

## O que o Terraform cria

Tudo no grupo de recursos `rg-aprovia` (variável `resource_group_name`). Os nomes com `<sufixo>` usam 5 caracteres
aleatórios.

| Arquivo | Recursos |
| --- | --- |
| `network.tf` | VNet `vnet-aprovia`, sub-rede, NSG (80/443 abertas; 22 só para `admin_ip_cidr`), IP público com DNS `aprovia-api-<sufixo>.<região>.cloudapp.azure.com` |
| `vm.tf` | VM Ubuntu 24.04 `vm-aprovia-api` com cloud-init, chave JWT compartilhada, desligamento às 23:30, Azure Monitor Agent, alertas de CPU e disponibilidade, cofre `rsv-aprovia` com backup diário às 03:00 |
| `templates/vm-cloud-init.yaml.tftpl` | Instala Ollama (`nomic-embed-text`, `qwen2-math`, `llama3`), API Python (gunicorn + systemd), nginx com HTTPS (Let's Encrypt) e o backup do MongoDB |
| `containerapps.tf` | Ambiente `cae-aprovia` e Container App `ca-aprovia-java` (porta 8090, 1 a 3 réplicas, probes em `/actuator/health`), alerta de reinícios |
| `postgres.tf` | PostgreSQL Flexible Server 16 `psql-aprovia-<sufixo>` (B1ms, ou General Purpose com HA por zona), banco `aprovia`, firewall, alertas de CPU e disco. Tem `prevent_destroy` |
| `storage.tf` | Storage Account `staprovia<sufixo>` (versionamento, soft delete, point-in-time restore), containers `aprovia-materiais`, `aprovia-profile-pictures` e `aprovia-backups`, filas `aprovia-chat-history` e `aprovia-notifications`, ciclo de vida dos backups (Cool em 7 dias, apagados em 90) |
| `functions.tf` | Plano Consumption Linux e Function App `func-aprovia-<sufixo>` (Python 3.11) com as variáveis do MongoDB, filas e Expo |
| `monitoring.tf` | Log Analytics `log-aprovia`, Application Insights `appi-aprovia`, grupo de ação por e-mail, testes de disponibilidade de `/health` e `/actuator/health`, alertas de API fora do ar, exceções, fila acumulando e disponibilidade do Storage |
| `dashboard.tf` | Workbook "AprovIA - Monitoramento do ambiente" (requisições, latência, disponibilidade, Function App, exceções, CPU/memória/disco da VM) |
| `schedule.tf` | Logic App que liga a VM às 08:00 de segunda a sexta (identidade gerenciada) |
| `budget.tf` | Orçamento mensal com avisos em 50% e 80% do gasto e na previsão de 100% |

O Terraform também injeta as variáveis de cada serviço: o `/etc/aprovia/api.env` da VM (MongoDB, JWT, CORS,
Storage, filas, Application Insights), os secrets e variáveis do Container App (PostgreSQL, JWT, Storage, senha do
admin) e as Application Settings da Function App.

`scripts/backup_mongodb.sh` é instalado na VM como `/usr/local/bin/aprovia-backup-mongodb` e roda todo dia às 23:00
(`mongodump` do Atlas para `aprovia-backups/mongodb/`).

## Variáveis

Copie `terraform/terraform.tfvars.example` para `terraform/terraform.tfvars` (fora do git) e preencha.

| Variável | Obrigatória | Uso / padrão |
| --- | :---: | --- |
| `subscription_id` | Sim | Assinatura Azure (`az account show --query id -o tsv`) |
| `alert_email` | Sim | Alertas, orçamento, aviso de desligamento da VM e certificado HTTPS |
| `mongo_connection_string` | Sim | URI do MongoDB Atlas (sensível) |
| `ssh_public_key` | Sim | Chave pública do usuário `azureuser` da VM |
| `cors_origins` | Sim | Origens aceitas pela API Python, ex.: `https://aprovia.vercel.app,http://localhost:5173` |
| `java_admin_password` | Sim | Senha do admin criado pela API Java (sensível) |
| `location` | Não | Região; padrão `brazilsouth` (a produção atual está em `eastus`) |
| `postgres_location` | Não | Região do PostgreSQL, se diferente de `location` |
| `vm_size` | Não | Padrão `Standard_D2s_v4` (2 vCPU / 8 GB, mínimo para os modelos) |
| `vm_zone` | Não | Padrão `1` |
| `admin_ip_cidr` | Não | Seu IP `/32` para SSH; vazio fecha a porta 22 |
| `admin_users` | Não | Admins da API Python; padrão `admin` |
| `mongo_db_name` | Não | Padrão `aprovia_db` |
| `expo_access_token` | Não | Token do Expo, se a "enhanced push security" estiver ativa |
| `api_repo_url`, `api_repo_branch` | Não | Repositório e branch da API Python clonados pela VM; padrão `main` |
| `java_image` | Não | Padrão `ghcr.io/medeirosfbia/manager_back:latest` |
| `java_min_replicas` | Não | Padrão `1` (sem cold start) |
| `postgres_high_availability` | Não | `true` liga a HA por zona (~US$ 250/mês); padrão `false` |
| `postgres_geo_backup`, `postgres_allowed_ips` | Não | Backup geo-redundante (padrão `true`) e IPs extras no firewall |
| `storage_replication` | Não | Padrão `ZRS` |
| `vm_auto_shutdown`, `vm_auto_start` | Não | Desligar às 23:30 / ligar às 08:00 em dias úteis; padrão `true` |
| `budget_amount`, `budget_start_date` | Não | Orçamento em USD (padrão `20`; `0` desliga) e mês de início |
| `tags` | Não | Tags de todos os recursos |

Saídas (`terraform output`): `api_python_url`, `api_java_url`, `function_app_name`, `workbook_url`, `vm_ssh`,
`storage_account_name`, `recovery_vault_name`, `postgres_fqdn` e, sensíveis, `storage_connection_string`,
`applicationinsights_connection_string`, `jwt_secret_b64` e `postgres_password`.

O `terraform.tfstate` guarda senhas e chaves: nunca vai para o git (está no `.gitignore`) e precisa ser guardado
em lugar seguro para alterar ou destruir o ambiente depois.

## Deploy do zero

Ordem: **código na `main` → imagem da API Java → MongoDB Atlas → Terraform → Function App → Vercel → app mobile →
verificação.**

### 1. Pré-requisitos

Contas: Azure (Azure for Students), GitHub, MongoDB Atlas, Vercel e Expo (EAS).

| Ferramenta | Para quê | Conferir |
| --- | --- | --- |
| Azure CLI | login e comandos na Azure | `az version` |
| Terraform 1.6+ | criar a infraestrutura | `terraform version` |
| Azure Functions Core Tools v4 | publicar a Function App | `func --version` |
| Node.js 22 | app mobile e web | `node -v` |
| Git e SSH | código e acesso à VM | `ssh -V` |

### 2. Publicar a imagem da API Java

1. Um push na `main` do `manager_back` dispara o workflow **Test and Deploy**. Espere os jobs `Build JAVA` e
   `Build and push image (GHCR)` ficarem verdes.
2. No GitHub, em **Packages** > `manager_back` > **Package settings**, deixe o pacote **Public**. Sem isso o
   Container Apps não baixa a imagem.

### 3. Preparar o MongoDB Atlas

1. Crie um cluster (o M0 gratuito serve) e um usuário com leitura e escrita.
2. Em **Network Access**, libere `0.0.0.0/0`: a Function App não tem IP fixo e o IP da VM só existe depois do
   Terraform.
3. Copie a connection string `mongodb+srv://...`. O banco `aprovia_db` e as coleções são criados no primeiro uso.

### 4. Preparar a Azure

```bash
az login
az account show --query "{assinatura:name, id:id}" -o table

# Uma vez por assinatura
for p in Microsoft.App Microsoft.OperationalInsights Microsoft.Insights Microsoft.AlertsManagement \
         Microsoft.DBforPostgreSQL Microsoft.RecoveryServices Microsoft.Web Microsoft.Storage \
         Microsoft.Compute Microsoft.Network Microsoft.Consumption Microsoft.DevTestLab Microsoft.Logic; do
  az provider register --namespace $p
done

ssh-keygen -t ed25519   # se ainda não tiver uma chave
```

### 5. Criar a infraestrutura

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # e preencha
terraform init
terraform plan -out plano.tfplan
terraform apply plano.tfplan
```

O `apply` leva de 15 a 25 minutos (o PostgreSQL é o mais demorado). Depois, o cloud-init da VM leva mais 15 a 25
minutos (baixa alguns GB de modelos):

```bash
ssh azureuser@<host da api_python_url>
sudo tail -f /var/log/cloud-init-output.log
sudo systemctl status aprovia ollama nginx
ollama list                                      # nomic-embed-text, qwen2-math, llama3

curl https://<host da api_python_url>/health    # {"mongodb":"up","status":"ok"}
curl https://<api_java_url>/actuator/health     # {"status":"UP"}
```

### 6. Publicar a Function App

```bash
cd aprovia_consumers_messaging/my_func_history
func azure functionapp publish <function_app_name> --python
```

Devem aparecer `ConsumirHistoricoQueue`, `EnviarNotificacaoQueue`, `VerificarRecibosPush` e `EnviarLembreteDiario`.

### 7. Deploy contínuo da API Java (opcional)

Para o push na `main` do `manager_back` atualizar o Container App sozinho, salve um service principal como secret
`AZURE_CREDENTIALS` no repositório:

```bash
az ad sp create-for-rbac --name gh-aprovia --role Contributor \
  --scopes /subscriptions/<id>/resourceGroups/rg-aprovia --sdk-auth
```

Sem ele, atualize à mão: `az containerapp update -n ca-aprovia-java -g rg-aprovia --image ghcr.io/medeirosfbia/manager_back:<sha>`.

### 8. Front-end web na Vercel

1. Importe o repositório `aprovia-reactnative` na Vercel (*Framework Preset*: **Other**; o `vercel.json` já define
   build e saída).
2. Em *Environment Variables*: `EXPO_PUBLIC_AUTH_API` = `api_java_url` e `EXPO_PUBLIC_API_URL` = `api_python_url`.
3. Faça o deploy. Mudou alguma variável? *Redeploy*, porque o Expo grava os valores no build.
4. Inclua a URL da Vercel em `cors_origins` (ou em `CORS_ORIGINS` no `/etc/aprovia/api.env` da VM).

### 9. App Android

No `aprovia-reactnative`, o perfil `preview` do `eas.json` já tem as URLs de produção:

```bash
npx eas build -p android --profile preview
```

### 10. Verificação final

- [ ] `/health` da API Python e `/actuator/health` da API Java respondem 200.
- [ ] Web: cadastro, login e foto de perfil (container `aprovia-profile-pictures`).
- [ ] Chat com o tutor responde em streaming e a conversa aparece no histórico (fila `aprovia-chat-history` →
      Function → MongoDB).
- [ ] Material enviado por um admin aparece no container `aprovia-materiais`.
- [ ] Workbook (`workbook_url`) com dados depois de uns 15 minutos de uso e testes de disponibilidade verdes.
- [ ] Primeiro backup da VM no cofre `rsv-aprovia` e primeiro dump em `aprovia-backups/mongodb/`.

## Dia a dia

| Tarefa | Como |
| --- | --- |
| Atualizar a API Python | `ssh` na VM: `cd /opt/aprovia/api && sudo -u aprovia git pull && sudo -u aprovia venv/bin/pip install -r requirements.txt && sudo systemctl restart aprovia` |
| Atualizar a API Java | push na `main` do `manager_back` (passo 7) |
| Atualizar o front web | push na `main` do `aprovia-reactnative` (deploy da Vercel) |
| Atualizar a Function App | repetir o passo 6 |
| Mudar variável da API Python | editar `/etc/aprovia/api.env` na VM e `sudo systemctl restart aprovia` (o cloud-init só roda na criação) |
| Ligar/desligar a VM | `az vm start` / `az vm deallocate -g rg-aprovia -n vm-aprovia-api` (ou o agendamento automático) |
| Backup manual do MongoDB | `ssh` na VM: `sudo -u aprovia /usr/local/bin/aprovia-backup-mongodb` |
| Demonstrar HA do PostgreSQL | `postgres_high_availability = true` + `terraform apply`; voltar para `false` no mesmo dia |
| Apagar tudo | remover o `prevent_destroy` de `postgres.tf` e rodar `terraform destroy` |

## Problemas comuns

| Sintoma | Causa e solução |
| --- | --- |
| `apply` falha por cota de vCPU ou série de VM bloqueada | Conta de estudante tem limites por região: troque `vm_size` ou `location` |
| PostgreSQL não cria na região | Use `postgres_location` com outra região |
| Function App não cria (`Y1` indisponível) | Plano Consumption sem cota na região: troque a `location` |
| Erro no orçamento | Oferta sem suporte a orçamento pela API: `budget_amount = 0` |
| Container App sem réplica | Imagem do GHCR privada ou inexistente (passo 2) |
| `/health` responde 503 | MongoDB inacessível: confira o `0.0.0.0/0` no Atlas e a connection string |
| HTTPS não funciona na VM | O certbot falhou: `sudo certbot --nginx -d <host> --redirect` |
| Erro de CORS no front | URL da Vercel fora do `cors_origins` / `CORS_ORIGINS` |
| Chat muito lento | VM sem GPU; uma VM maior ajuda, com custo maior |

## Custos (aproximados, Azure for Students)

| Recurso | Custo |
| --- | --- |
| VM da API Python ligada 24 h | o maior gasto; o desligamento noturno e o liga/desliga reduzem bastante |
| API Java, 1 réplica (0,5 vCPU, 1 GiB) | ~US$ 10 a 15/mês |
| PostgreSQL B1ms, Function App, Storage, Log Analytics (cota de 1 GB/dia) | gratuito ou poucos dólares |
| `postgres_high_availability = true` | ~US$ 250/mês: só para demonstração |

O orçamento (`budget_amount`, padrão US$ 20) avisa por e-mail antes de o crédito acabar.

## Equipe

Allan Deyvison, Beatriz Medeiros e Nickolas Aparecido — Fatec, 6º semestre.
