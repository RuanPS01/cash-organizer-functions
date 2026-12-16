# Cash Organizer: backend Firebase (Firestore)

Configurações de backend do Cash Organizer: **Firestore rules** e **indexes**, com
pipeline de deploy automático para o Firebase.

O app roda 100% no frontend (repositório `cash-organizer-web`), conversando
diretamente com o Firestore — **toda a lógica de funcionamento fica no web app**,
e este repositório é a fonte da verdade das regras de segurança. Não há Cloud
Functions, então tudo funciona no **plano gratuito (Spark)** do Firebase.

## Estrutura

```
firebase.json            configuração do projeto (firestore + emulador)
.firebaserc              alias do projeto (troque pelo id do seu projeto p/ uso local)
firestore.rules          regras de segurança do Firestore
firestore.indexes.json   índices compostos (nenhum necessário por enquanto)
```

### Regras de segurança

O app não usa Firebase Auth: o acesso é protegido pelo conhecimento do nome +
senha do compartimento (o cliente valida o hash SHA-256 armazenado). As regras:

- bloqueiam `list` na coleção `compartments` (não dá para enumerar compartimentos);
- tornam o `passwordHash` e o nome do compartimento imutáveis, deixando mudar
  só o mês corrente (`currentMonth`), a renda mensal líquida (`monthlyIncome`)
  e as preferências de leitura da tela Adicionar: o modo (`addMode`, que só
  aceita `manual`, o padrão, ou `import`) e, no card de estatísticas, a categoria e a
  origem acompanhadas (`weekCategoryId` e `weekOriginId`) e a aba aberta
  (`addStatsTab`, que só aceita `month`, `category` ou `origin`). Tudo isso
  fica no compartimento para valer em qualquer aparelho;
- validam a estrutura básica dos documentos (tipos, valores em centavos >= 0 etc.);
- em `expenses`, liberam a edição do lançamento feita no histórico do mês:
  `amount`, `description`, a classificação (`categoryId`, `categoryName`,
  `originId`, `originName`), a data do gasto (`createdAt`) e a semana (`week`).
  A reclassificação em lote usa a
  mesma regra, tocando só a classificação. Qualquer outro campo segue
  bloqueado, e o lançamento nunca muda de mês: editar a data reescreve os dois
  campos, não move o documento de coleção;
- em `months/{ym}/originEntries`, liberam a linha de origem do mês (nome, gasto
  ideal e status de pagamento), que é como a aba Pagamento acompanha o que já
  foi pago em cada forma de pagamento;
- em `origins` e em `months/{ym}/originEntries`, aceitam `idealAmount`, o gasto
  ideal do mês da origem (inteiro em centavos, no mesmo modelo do ideal da
  categoria). A validação trata o campo como opcional, porque a origem e a
  linha de mês criadas antes dele não têm a chave;
- no documento do mês, aceitam `currentWeek` (a semana corrente, de 1 a 4, que
  o usuário vira no botão da aba Adicionar), `weekChangedAt` e `income`, a renda
  líquida daquele mês (inteiro em centavos, opcional): ela é copiada do
  compartimento quando o mês nasce e fica no mês para que mudar a renda hoje não
  reescreva o restante de um mês já fechado. Aceitam também `extraIncome`, a
  renda extra só daquele mês (inteiro em centavos >= 0, opcional), informada no
  card de Renda da tela Gerenciar: o mês novo nasce sem ela, e por isso ela
  volta a zero na virada;
- em `plans`, liberam o planejamento financeiro da aba Planejamento do app:
  nome, tipo (`accumulate` para "quanto vou juntar" e `goal` para "quanto
  guardar por mês"), valores em centavos (`monthlyAmount`, `targetAmount` e
  `initialAmount`), prazo em meses (`durationMonths`, de 1 a 600, mais a
  unidade digitada em `durationUnit`), primeiro mês (`startMonth`, `YYYY-MM`) e
  o rendimento opcional (`rateMode` `none`, `annual` ou `cdi`, com `annualRate`,
  `cdiRate` e `cdiPercent` inteiros em centésimos de ponto percentual, e
  `incomeTax` para descontar o imposto de renda). O plano guarda as entradas da
  simulação, e o resultado é calculado no app. O acompanhamento do plano em
  curso também fica nele, opcional: `trackedFrom` (`YYYY-MM` ou `null`, o mês em
  que o plano entrou nos gastos fixos) e `progress` (mapa com o planejado e o
  guardado de cada mês fechado, gravado na virada). Remoção é desativação, então
  `delete` continua bloqueado;
- em `fixedExpenses` e em `months/{ym}/fixedEntries`, aceitam `planId` (string
  ou `null`, opcional), que marca o gasto fixo de planejamento: o valor mensal
  de um plano incluído no mês como conta parcelada, uma parcela por mês do
  prazo. Em `fixedEntries` aceitam também `paidAmount` (inteiro em centavos ou
  `null`, opcional), o valor guardado quando esse gasto fica pago em parte;
- em `settings/{settingId}`, liberam só o documento `ai`, a configuração de
  IA do compartimento (a fila de até 6 modelos em `chain`, as instruções de
  cada uso em `instructions`, hoje `categorize` e `analysis`, e `updatedAt`).
  Ele aceita só essas chaves (`hasOnly`) e pode ser apagado (o "Remover" da
  tela de IA). A chave de API chega aqui já cifrada no app, com uma chave
  derivada da senha do compartimento: a leitura continua aberta a quem sabe o
  id, como no resto;
- em `importedItems`, liberam o registro de importação de fatura: um documento
  por compra já revisada, com `kind` (`expense`, `fixed` ou `skipped`), `key`,
  `ym` (`YYYY-MM`), `refId`, `amount` (inteiro em centavos), `until`
  (`YYYY-MM` ou `null`, o último mês da compra parcelada) e `createdAt`. O
  `update` existe porque a mesma chave volta a ser gravada quando uma compra
  parcelada idêntica entra depois do fim da anterior, ou quando o lançamento
  de uma compra importada foi apagado e ela entra de novo. O `delete` só vale
  para a compra ignorada (`kind == 'skipped'`), que é o que a limpeza dos
  gastos variáveis do mês apaga; o registro de compra importada continua sem
  `delete`, porque guarda o histórico de categorias por estabelecimento;
- em `aiAnalyses/{ym}`, liberam a análise de IA do mês (subaba das
  Estatísticas): um documento por mês, com id `YYYY-MM`, e só as chaves
  `payload` (texto JSON com a análise e o retrato das métricas, até 500 mil
  caracteres), `model` (até 200 caracteres), `dataHash` (assinatura dos
  lançamentos quando a análise foi feita, até 128 caracteres), `createdAt` e
  `version` (inteiros). Gerar de novo substitui a anterior; `delete` fica
  bloqueado;
- em `months/{ym}/expenses` (create) e em `fixedExpenses`, aceitam `importKey`
  (string, opcional): a chave da compra que veio da fatura importada. Ela fica
  fora da lista de campos do `update` do lançamento, então não muda depois de
  criada;
- em `months/{ym}/expenses` (create), aceitam `addedAt` (inteiro > 0,
  opcional): o momento do cadastro, que ordena no histórico os gastos do mesmo
  dia na ordem em que entraram (na importação, na ordem da revisão). Também
  fica fora do `update`: editar o lançamento não muda a ordem dele;
- em `fixedExpenses` e em `months/{ym}/fixedEntries`, tratam `idealAmount` como
  opcional. O gasto fixo não tem mais gasto ideal separado (o valor da conta é o
  próprio previsto do mês), então o app parou de escrever esse campo: enquanto a
  regra o exigia, toda gravação de gasto fixo era recusada, inclusive a criação
  das linhas de um mês novo. A validação continua existindo para os documentos
  gravados antes da mudança, que ainda carregam a chave.

O Firestore nega tudo que não está explicitamente liberado, então **coleção nova
no app exige bloco novo aqui**. Hoje existem `fixedExpenses`, `categories`,
`origins`, `plans`, `settings`, `importedItems`, `aiAnalyses` e `months` (com
`fixedEntries`, `categoryEntries`, `originEntries` e `expenses`). Sem o bloco,
a tela do app falha com `permission-denied` sem conseguir nem listar.

## Desenvolvimento local

```bash
# emulador do Firestore com as rules deste repo
npx firebase-tools emulators:start
```

## Deploy (GitHub Actions)

O workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) roda a
cada push na `main` e executa:

```
firebase deploy --only firestore --project $FIREBASE_PROJECT_ID
```

Secrets necessárias em **Settings → Secrets and variables → Actions**:

| Secret | Conteúdo |
| --- | --- |
| `FIREBASE_PROJECT_ID` | O id do projeto no Firebase (ex.: `cash-organizer-a1b2c`). |
| `FIREBASE_SERVICE_ACCOUNT` | O JSON completo de uma chave de service account com permissão de deploy (**Service Accounts → Keys → Add key → JSON**). Cole o conteúdo do arquivo inteiro na secret. |

### Papéis (IAM) da service account

A service account usada no deploy (pode ser a `firebase-adminsdk` do projeto)
precisa dos papéis abaixo em **IAM & Admin → IAM → editar principal**:

| Papel | Motivo |
| --- | --- |
| **Firebase Admin** (`roles/firebase.admin`) | Deploy das rules e indexes do Firestore. |
| **Service Usage Consumer** (`roles/serviceusage.serviceUsageConsumer`) | O firebase-tools checa se as APIs do projeto estão habilitadas; sem isso o deploy falha com `403 Permission denied to get service [firestore.googleapis.com]`. |

## E se um dia eu precisar de Cloud Functions?

Functions exigem o plano Blaze. Se o projeto for atualizado no futuro, basta
recriar o diretório `functions/` (o histórico deste repositório tem uma versão
funcional em TypeScript), voltar o bloco `functions` no `firebase.json` e trocar
o `--only firestore` do workflow por `--only firestore,functions` — além de
adicionar o papel **Service Account User** à service account e habilitar as APIs
`cloudfunctions`, `cloudbuild`, `artifactregistry`, `eventarc`, `run` e `pubsub`.
