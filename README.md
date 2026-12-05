# Laboratório AWS — Lançamento e Gerenciamento com AWS CloudFormation

Projeto de aprendizado prático sobre **Infraestrutura como Código (IaC)** na AWS com o **AWS CloudFormation**. O laboratório começa com um modelo simples que cria um bucket S3, evolui para o provisionamento de uma aplicação web em EC2 e termina atualizando a mesma pilha para uma arquitetura com **Elastic Load Balancing** e **Auto Scaling**. O foco é entender como declarar recursos, revisar mudanças com segurança e atualizar ambientes sem recriar tudo manualmente.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ID de conta, IP real ou ARN é publicado aqui.

## Objetivos

- Criar e excluir uma pilha do CloudFormation a partir de um modelo YAML.
- Entender a estrutura de um template: descrição, parâmetros, mapeamentos, recursos e saídas.
- Usar `DeletionPolicy: Retain` para preservar um bucket S3 ao remover a pilha.
- Provisionar uma aplicação web simples em EC2 com scripts de inicialização do CloudFormation.
- Atualizar uma pilha existente alterando parâmetros e aplicando um novo modelo.
- Revisar mudanças com *change set* antes da execução.
- Evoluir a arquitetura para alta disponibilidade com Launch Template, Auto Scaling Group e Load Balancer.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Pilha (stack)** | Conjunto de recursos criados, atualizados e removidos como uma unidade |
| **Template YAML/JSON** | Declaração dos recursos e de suas dependências |
| **Recursos e saídas** | Criação de recursos AWS e exposição de valores úteis (nome do bucket, URL) |
| **Parâmetros** | Entrada de valores no deploy, como ambiente, VPC e sub-rede |
| **Mapeamentos** | Escolha de configurações por chave, como tipo de instância por ambiente |
| **DeletionPolicy** | Controle do que acontece com um recurso quando a pilha é excluída |
| **Change set** | Pré-visualização das alterações antes de aplicar a atualização |
| **cfn-init / cfn-hup** | Instalação e atualização de software na instância com base nos metadados |
| **Atualização de pilha** | Mudança de propriedades, tags, regras de segurança e função IAM |
| **Auto Scaling + ELB** | Evolução de uma instância única para aplicação balanceada e escalável |

## Cenário

Uma equipe precisa padronizar implantações na AWS e evitar configurações manuais repetidas. A solução é usar modelos do CloudFormation para descrever a infraestrutura como código.

O exercício acontece em etapas: primeiro um recurso isolado (bucket S3), depois uma aplicação web em uma instância EC2 e, por fim, uma atualização que transforma essa aplicação em um conjunto com balanceamento de carga e escalabilidade automática.

## Arquitetura

![Arquitetura do laboratório de AWS CloudFormation](images/arquitetura-cloudformation.svg)

Evolução resumida:

- **Etapa 1:** o CloudFormation cria um bucket S3 e expõe o nome na saída da pilha.
- **Etapa 2:** o template provisiona uma instância EC2, security group, IP elástico e instala a aplicação web.
- **Etapa 3:** a pilha é atualizada para trocar tipo de instância, tags, regras e perfil IAM.
- **Etapa 4:** o modelo passa a usar Launch Template, Auto Scaling Group e Application Load Balancer.

## Pré-requisitos

- Conta AWS com permissões para CloudFormation, S3, EC2, ELB, Auto Scaling e IAM.
- VPC e sub-rede pública disponíveis para a etapa da aplicação web.
- Navegador para acessar o Console de Gerenciamento da AWS.
- Noções básicas de YAML, EC2, redes e segurança na AWS.

> Em ambiente de laboratório, alguns recursos (como papéis IAM e rede) podem já existir. Em conta própria, valide permissões e custos antes de criar a pilha.

## Passo a passo (resumo da prática)

### 1) Criar um bucket S3 com CloudFormation

1. Abrir **CloudFormation** → **Create stack** → **With new resources**.
2. Enviar um template YAML com um recurso `AWS::S3::Bucket` e bloqueio de acesso público.
3. Nomear a pilha (ex.: `Lab-1`) e criar.
4. Acompanhar os eventos até o status `CREATE_COMPLETE`.
5. Conferir a aba **Outputs** e validar o bucket no console do S3.

Exemplo conceitual de recurso:

```yaml
Resources:
  BucketDoLaboratorio:
    Type: AWS::S3::Bucket
    Properties:
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
```

### 2) Excluir a pilha e observar o comportamento

1. Selecionar a pilha e usar **Delete**.
2. Aguardar `DELETE_COMPLETE`.
3. Confirmar no S3 que o bucket criado pela pilha foi removido.

Isso mostra o comportamento padrão: recursos gerenciados pela pilha são removidos junto com ela, salvo quando a política de retenção diz o contrário.

### 3) Preservar o bucket com DeletionPolicy

1. Usar um template com `DeletionPolicy: Retain` no bucket.
2. Criar uma nova pilha (ex.: `Lab-2`).
3. Confirmar a criação do bucket.
4. Excluir a pilha.
5. Verificar que o bucket permanece no S3.

```yaml
Resources:
  BucketDoLaboratorio:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
```

Esse padrão é útil para dados que não devem desaparecer em uma exclusão acidental da pilha.

### 4) Provisionar a aplicação web

1. Criar a pilha (ex.: `Lab-3`) com um template que recebe parâmetros como ambiente, VPC e sub-rede pública.
2. Permitir que o CloudFormation crie recursos IAM quando o template solicitar.
3. Aguardar a criação da instância EC2, security group e endereço elástico.
4. Abrir a URL da saída `WebsiteURL` e confirmar que a página PHP responde.

O template usa metadados e scripts auxiliares para instalar servidor web e publicar uma página simples. O `cfn-hup` monitora mudanças nos metadados para reaplicar configurações quando a pilha é atualizada.

### 5) Atualizar propriedades com parâmetro

1. Selecionar a pilha e iniciar **Update stack**.
2. Criar um *change set* mantendo o template e alterando o parâmetro de ambiente (por exemplo, `dev` para `prod`).
3. Revisar o que será modificado.
4. Executar o *change set*.
5. Confirmar no EC2 que o tipo de instância mudou conforme o mapeamento do template.

O *change set* ajuda a entender o impacto antes de aplicar a mudança.

### 6) Aplicar novo template com tags e regra de acesso

1. Criar um *change set* com um template atualizado.
2. Revisar as diferenças: tag `Name` na instância e regra de entrada adicional no security group.
3. Executar a atualização.
4. Validar no console do EC2 que a tag apareceu e que a aplicação continua acessível.

Mudanças em propriedades podem ter impactos diferentes: algumas são aplicadas no lugar, outras exigem recriação do recurso.

### 7) Evoluir para Auto Scaling e Load Balancer

1. Criar um novo *change set* com o template da versão escalável.
2. Informar os parâmetros exigidos (como AZ da sub-rede pública).
3. Revisar a criação de Launch Template, Auto Scaling Group e Load Balancer.
4. Executar a atualização e aguardar a estabilização.
5. Abrir a nova URL da saída, agora apontando para o DNS do balanceador.

Resultado esperado: a aplicação passa a responder por meio do ELB, com capacidade de escalar conforme a demanda.

## Verificações úteis

| Verificação | Resultado esperado |
|---|---|
| Status da pilha após criação | `CREATE_COMPLETE` |
| Saída do bucket | Nome do bucket exibido em **Outputs** |
| Exclusão da pilha Lab-1 | Bucket removido |
| Exclusão da pilha Lab-2 | Bucket mantido por `DeletionPolicy: Retain` |
| URL da aplicação (instância única) | Página PHP acessível |
| Atualização de parâmetro | Tipo de instância alterado conforme o ambiente |
| Atualização de template | Tag e regras de segurança aplicadas |
| Atualização para ELB/ASG | URL passa a usar DNS do load balancer |

## Boas práticas

- Tratar templates como código: versionar, revisar e documentar mudanças.
- Usar *change sets* antes de atualizar pilhas importantes.
- Definir `DeletionPolicy` conscientemente para recursos com dados.
- Aplicar o princípio do menor privilégio em perfis IAM usados por instâncias.
- Restringir regras de security group ao necessário; evitar abrir portas administrativas para toda a internet.
- Usar parâmetros e mapeamentos para separar configuração de estrutura.
- Nomear pilhas, recursos e tags de forma consistente.
- Validar custos de EC2, ELB e Auto Scaling antes de testes em conta própria.
- Preferir atualizações pequenas e verificáveis em vez de mudanças grandes de uma vez.

## Limpeza

1. Excluir as pilhas criadas no CloudFormation.
2. Confirmar que instâncias, load balancer, Auto Scaling Group e security groups foram removidos.
3. Verificar no S3 se há bucket com `Retain` que precise ser esvaziado e excluído manualmente.
4. Revisar IPs elásticos, volumes e perfis criados apenas para o teste.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-cloudformation.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial do AWS CloudFormation (AWS), disponível em https://docs.aws.amazon.com/cloudformation/.

---

**Data da atividade:** 15 de outubro de 2026.
