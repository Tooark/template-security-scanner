# Projeto-espelho para um CI/CD Catalog self-hosted

🌍 **Idiomas:** [![USA Flag](https://flagcdn.com/w20/us.png) English](README.md) · ![Brazil Flag](https://flagcdn.com/w20/br.png) **Português (este arquivo)**

O GitLab só lista componentes que vivem em um projeto da própria instância,
então um repositório do GitHub não pode ser publicado no catálogo diretamente.
Este diretório traz o pipeline de um pequeno projeto-espelho que fecha essa
lacuna: ele acompanha os releases de
[`Tooark/template-security-scanner`](https://github.com/Tooark/template-security-scanner),
copia o `templates/` de cada release que ainda não publicou e publica cada um
no catálogo interno. O README e o `examples/` vão junto,
[reescritos](#o-que-a-página-do-catálogo-mostra) para que a página do catálogo
mostre o include do espelho, e não o do GitHub.

O GitHub continua sendo a fonte da verdade. Nada é escrito aqui.

## O que o pipeline faz

Dois tipos de pipeline rodam no espelho, com um job cada:

| Pipeline             | Disparado por                                           | Job       | O que faz                                                                                                                         |
| -------------------- | ------------------------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Na branch padrão     | o agendamento semanal, **Run pipeline** ou um push nela | `sync`    | Lista os releases de origem e, do mais antigo ao mais novo, faz o commit dos arquivos de cada um ainda sem tag aqui e envia a tag |
| Em uma tag de versão | o `sync`, que envia uma tag por release                 | `release` | Publica aquela tag no CI/CD Catalog                                                                                               |

Nada mais dispara um pipeline: o `workflow:rules` deixa de fora qualquer outra
branch e qualquer tag que não seja um `MAJOR.MINOR.PATCH` puro. É de propósito.
O `sync` envia os commits dele para a branch padrão, então nunca pode rodar a
partir de outra, e só as tags que ele cria são publicadas.

**A verificação semanal é o agendamento, e quem cria o agendamento é você.** O
GitLab guarda os agendamentos de pipeline no projeto, não no repositório, então
o `.gitlab-ci.yml` não tem como trazer um. O
[passo 6](#configuração-inicial) da configuração cria o agendamento. Até lá, o
espelho só procura um release novo quando alguém roda o pipeline à mão, e o
`sync` avisa isso no log sempre que não foi disparado por um agendamento.

Rodar o `sync` de novo quando nada mudou não faz nada, então o agendamento pode
ser tão frequente quanto você quiser. Duas execuções nunca se sobrepõem: o
`sync` segura um `resource_group`, então uma execução manual que encontra a
agendada espera por ela e depois não acha mais nada para publicar.

O `sync` publica todos os releases que faltam, não só o mais novo. Um patch que
saiu na mesma semana da versão seguinte ainda chega ao catálogo, e uma correção
lançada mais tarde para uma linha antiga também — do contrário, `@1.3` pararia
no patch que o agendamento calhou de pegar. A branch padrão acompanha o release
mais novo; uma linha antiga é publicada só pela tag. Por isso, um espelho novo
publica todo o histórico de releases no primeiro sync, com um pipeline de
release por versão.

O job `release` roda o `glab`, que a keyword `release` usa a partir do GitLab
18.0. Em uma instância mais antiga, troque a imagem dele por
`registry.gitlab.com/gitlab-org/release-cli`.

## O que a página do catálogo mostra

O catálogo mostra o `README.md` do espelho, e esse arquivo é escrito para o
GitHub: os includes dele são remotos, e os links levam ao `github.com`. Quem
encontrou o componente no seu catálogo deve poder copiar o que a página mostra.
Por isso o `sync` copia o `README.md` e o `examples/` junto com o `templates/`,
e reescreve os dois antes de fazer o commit de um release:

| No release do GitHub                                                                                           | No espelho                                                           |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `remote: "https://raw.githubusercontent.com/Tooark/template-security-scanner/v<version>/templates/<name>.yml"` | `component: $CI_SERVER_FQDN/<caminho do espelho>/<name>@<version>`   |
| `component: $CI_SERVER_FQDN/tooark/ci-security-scanner/<name>@<version>`                                       | `component: $CI_SERVER_FQDN/<caminho do espelho>/<name>@<version>`   |
| Um link para `github.com/Tooark/template-security-scanner/blob/main/examples/...`                              | Um link para `examples/...` no espelho, na tag daquela versão        |
| As linhas entre um comentário `github-only:start` e um `github-only:end`                                       | Nada: é assim que a origem marca o que só vale para o include remoto |

O caminho é o `$CI_PROJECT_PATH` do espelho, então a página fica certa onde
quer que o projeto esteja, e os `inputs:` de um include ficam como estão: um
componente recebe os mesmos. Só são alterados os includes de um template que o
release traz. Todo o resto do README continua apontando para o GitHub, que é
onde ficam o changelog, o README em português e as issues.

Um include remoto fica de propósito, o que é pinado em um hash de commit em
_Security notes_: só um include remoto permite isso.

O repositório de origem testa a reescrita a cada mudança no README e nos
exemplos dele, na mesma imagem em que o job `sync` roda.

## Configuração inicial

1. **Crie o projeto** na sua instância do GitLab, por exemplo
   `tooark/ci-security-scanner`. Dê a ele uma **descrição** — o catálogo se
   recusa a publicar um projeto sem uma.

2. **Coloque nele o primeiro arquivo**, o `.gitlab-ci.yml` deste diretório, na
   raiz do repositório:

   ```bash
   git clone https://gitlab.example.com/tooark/ci-security-scanner.git
   cd ci-security-scanner
   curl -fsSLO https://raw.githubusercontent.com/Tooark/template-security-scanner/main/catalog-mirror/.gitlab-ci.yml
   git add .gitlab-ci.yml
   git commit -m "chore: add catalog sync pipeline"
   git push
   ```

   `templates/`, `examples/`, `README.md`, `LICENSE` e `VERSION` chegam com o
   primeiro sync — não é preciso copiá-los à mão.

3. **Marque-o como recurso do catálogo**: em _Settings > General > Visibility,
   project features, permissions_, ligue **CI/CD Catalog project** (papel
   Owner). O projeto só pode ser encontrado depois que o primeiro release for
   publicado.

   Faça isso antes de rodar o primeiro pipeline de tag. O job `release` só
   publica no catálogo se a opção já estiver ligada; ligá-la depois não publica
   os releases que já existem.

4. **Crie um project access token** com o escopo `write_repository` e o papel
   Maintainer, para que o job `sync` possa enviar commits e tags. Adicione-o em
   _Settings > CI/CD > Variables_ como:

   | Variável             | Valor                  | Flags             |
   | -------------------- | ---------------------- | ----------------- |
   | `CATALOG_PUSH_TOKEN` | o project access token | Masked, Protected |

   Se a branch padrão for protegida, marque a variável como protegida e permita
   que o token faça push nela, ou tire a proteção da variável.

5. **Deixe o token passar pela proteção de branch**: em
   _Settings > Repository > Protected branches_, o usuário do token precisa de
   permissão de push na branch padrão, e _Protected tags_ precisa permitir que
   ele crie tags.

6. **Adicione o agendamento semanal.** É ele que faz o espelho procurar um
   release novo sozinho: _Build > Pipeline schedules > New schedule_, cron
   `0 6 * * 1` (segundas às 06:00) na branch padrão, com **Activated** marcado.
   Ou pelo terminal, com o [`glab`](https://gitlab.com/gitlab-org/cli)
   autenticado na instância:

   ```bash
   glab schedule create --repo tooark/ci-security-scanner \
     --cron "0 6 * * 1" --cronTimeZone "UTC" --ref main \
     --description "Weekly sync with Tooark/template-security-scanner"
   ```

   O agendamento roda como quem o criou. Se essa conta for bloqueada ou sair do
   projeto, o agendamento dela para de gerar pipelines, e o espelho deixa de
   acompanhar a origem sem avisar; outro maintainer assume o agendamento com
   **Take ownership** na mesma página.

   Para verificar na hora em vez de esperar a segunda-feira, aperte o botão de
   play do agendamento, ou use _Build > Pipelines > Run pipeline_ na branch
   padrão.

7. Se quiser, defina `UPSTREAM_TOKEN` com um token do GitHub. Ele só é
   necessário se a instância dividir o IP de saída com tráfego suficiente para
   bater no limite do GitHub para acesso sem autenticação, de 60 requisições
   por hora.

## Usando o componente publicado

Depois que o primeiro release chega, os projetos da instância o incluem pelo
caminho:

```yaml
include:
  - component: $CI_SERVER_FQDN/tooark/ci-security-scanner/full-scan@2.0.0
    inputs:
      image: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
      trivy_severity: "CRITICAL,HIGH"
```

`$CI_SERVER_FQDN` resolve para o host da instância, então o mesmo trecho
funciona em qualquer projeto sem fixar o domínio. O README e os exemplos que o
espelho publica já trazem esse include, com o caminho do seu projeto no lugar
de `tooark/ci-security-scanner`.

A versão depois do `@` também pode ser parcial. O GitLab a resolve quando o
pipeline é criado, para a versão mais nova que combina com ela entre as
publicadas no catálogo:

| Referência | Resolve para                                  | Use quando                              |
| ---------- | --------------------------------------------- | --------------------------------------- |
| `@2.0.0`   | Exatamente aquela versão                      | Pipeline reproduzível                   |
| `@2.0`     | 2.0.x mais nova do catálogo                   | Atualização automática de patch         |
| `@2`       | 2.x.x mais nova do catálogo                   | Atualização automática de minor e patch |
| `@~latest` | Versão mais nova, inclusive de uma major nova | Nunca em pipeline que importa           |

Elas não são tags: o espelho envia só a versão completa, e não precisa de uma
tag flutuante `2` ou `2.0` para acompanhar as `v2` e `v2.0` da origem. Um patch
novo chega a `@2.0` e `@2` assim que o job de release dele o publica.

O catálogo começa na 1.1.0, a primeira versão que a origem publicou como
release; não existe `@1.0.0` para pinar.

### Quando a origem lança uma major nova

O `sync` publica a 2.0.0 como qualquer outro release, e não precisa de mudança
para isso: a branch padrão passa para ela, e a página do catálogo também. Os
projetos que incluem o componente, não. `@1`, `@1.6` e `@1.6.0` continuam
resolvendo para os releases 1.x, que ficam no catálogo; só `@~latest` atravessa
para a major nova. Um projeto muda quando alguém edita o include dele, com as
[notas do release 2.0.0](https://github.com/Tooark/template-security-scanner/releases/tag/v2.0.0)
à mão: um include que passa um input removido pela major nova é recusado, e o
pipeline dele não é criado.

Uma correção da 1.x lançada depois da 2.0.0 também é publicada, só pela tag.

### A imagem do scanner não é espelhada

O `sync` copia os templates, não a imagem que eles rodam. Cada release pina uma
tag de `ghcr.io/tooark/security-scanner`, então uma instância que a baixa de um
registry próprio, pelo input `scanner_image`, precisa dessa tag lá antes que um
projeto passe para o release. Até lá, o job não chega a começar: falha no pull
da imagem.

O `VERSION` que o `sync` grava no espelho diz qual é a tag. A partir de um
clone do espelho, com o docker autenticado nesse registry, isto a copia para
todas as arquiteturas:

```bash
git pull
. ./VERSION
docker buildx imagetools create \
  --tag "registry.example.com/security-scanner:$SCANNER_VERSION" \
  "$SCANNER_IMAGE:$SCANNER_VERSION"
```

Mantenha lá as tags antigas enquanto algum projeto incluir um componente mais
antigo.

## Atualizando o pipeline do espelho

O `sync` substitui `templates/`, `examples/`, `README.md`, `LICENSE` e
`VERSION`, e mais nada. O `.gitlab-ci.yml` do espelho é local, então uma
correção no pipeline deste diretório não chega sozinha a um espelho. Quando o
[changelog](../CHANGELOG.md) citar uma mudança no espelho do catálogo, baixe o
arquivo de novo e faça o commit:

```bash
cd ci-security-scanner
git pull
curl -fsSLO https://raw.githubusercontent.com/Tooark/template-security-scanner/main/catalog-mirror/.gitlab-ci.yml
git commit -am "chore: update the catalog sync pipeline"
git push
```

Esse push dispara um `sync` na branch padrão, que já serve de teste do arquivo
novo. As versões já publicadas não são alteradas, e as variáveis, o token e o
agendamento ficam como estão.

Isso inclui o README delas. Uma mudança no que o `sync` grava, como a
[reescrita dos includes](#o-que-a-página-do-catálogo-mostra), chega à página do
catálogo com o próximo release que a origem publicar, e as versões anteriores a
ela ficam com os arquivos com que foram publicadas.

## Migrando um espelho existente para este repositório

Até a 1.2.0, os templates eram lançados a partir de um repositório chamado
`Tooark/ci-security-scanner`. Ele foi renomeado para
[`Tooark/action-security-scanner`](https://github.com/Tooark/action-security-scanner)
e hoje é só a GitHub Action. Um espelho configurado naquela época ainda tem
`UPSTREAM_REPO: "Tooark/ci-security-scanner"`; o GitHub redireciona esse nome
para o repositório renomeado, então o job `sync` encontra um release sem
`templates/` e falha com `upstream release is missing templates`.

Aponte-o para cá. Edite o `UPSTREAM_REPO` no `.gitlab-ci.yml` do espelho:

```yaml
variables:
  UPSTREAM_REPO: "Tooark/template-security-scanner"
```

ou deixe o arquivo como está e adicione `UPSTREAM_REPO` com esse valor em
_Settings > CI/CD > Variables_ — uma variável do projeto vence a do arquivo.
Nada mais muda: as versões já publicadas ficam como estão, e o próximo `sync`
publica todos os releases deste repositório para os quais o espelho ainda não
tem tag.

## Correspondência de versões

As tags do GitHub levam o prefixo `v` (`v1.0.0`); o catálogo espera uma versão
semântica pura (`1.0.0`). O job `sync` tira o prefixo, então a `v1.2.3` da
origem vira a versão `1.2.3` do catálogo.

## Quando um sync dá errado

| Sintoma                                                             | Causa                                                                                                                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CATALOG_PUSH_TOKEN is not set`                                     | A variável de CI/CD não existe, ou é protegida e a branch não é                                                                                                                                                                                                                                                                              |
| `remote: You are not allowed to push code to this project` (403)    | O push se autenticou como algo que não pode fazer push. O runner reescreve a URL simples do projeto para uma com o `CI_JOB_TOKEN`, que é só leitura; o pipeline evita isso enviando para uma URL `oauth2@`, então confira se ela não foi alterada. Se não foi, falta ao token o escopo `write_repository` ou o papel Maintainer              |
| `You are not allowed to push code to protected branches`            | O usuário do token não tem permissão de push na branch padrão, ou _Protected tags_ não o deixa criar tags                                                                                                                                                                                                                                    |
| O job de release passa, mas o catálogo continua vazio               | A opção **CI/CD Catalog project** estava desligada quando o job rodou. Ligue-a, apague o release (_Deploy > Releases_) e rode de novo o job `release`; ele chama o `glab` com `--no-update`, então falha enquanto o release existir                                                                                                          |
| O job de release falha com `Project must have a description`        | Preencha a descrição em _Settings > General_ e rode o job de novo. `Project must have a README` e `Project must contain components` indicam que falta o `README.md` ou o `templates/` no commit da tag                                                                                                                                       |
| `found no release of ... tagged vMAJOR.MINOR.PATCH`                 | O `UPSTREAM_REPO` indica um repositório sem nenhum release publicado com tag `vX.Y.Z`; rascunhos e prereleases não contam                                                                                                                                                                                                                    |
| `API rate limit exceeded`                                           | Defina `UPSTREAM_TOKEN` com um token do GitHub                                                                                                                                                                                                                                                                                               |
| Um release saiu na origem e nunca chega ao catálogo                 | Nenhum pipeline rodou desde então. Em _Build > Pipeline schedules_, confira se o agendamento existe, está **ativo** e tem um dono que ainda pode rodar pipelines; depois aperte o botão de play dele. Um log do `sync` que abre com `started by 'web', not by a schedule` em toda execução significa que nenhuma execução agendada aconteceu |
| A página do catálogo mostra includes de `raw.githubusercontent.com` | A versão mais nova foi publicada por um `.gitlab-ci.yml` anterior à reescrita. [Atualize o arquivo](#atualizando-o-pipeline-do-espelho); a página muda com o próximo release da origem                                                                                                                                                       |
| Nenhum pipeline começa para uma branch ou uma tag                   | É o esperado para qualquer branch que não seja a padrão e para uma tag que não seja um `MAJOR.MINOR.PATCH` puro: o `workflow:rules` deixa as duas de fora                                                                                                                                                                                    |
| O `sync` fica em _waiting for resource_                             | Outro `sync` está rodando; os dois dividem um `resource_group`. Ele começa quando o primeiro termina                                                                                                                                                                                                                                         |
| Um projeto que passou para uma versão nova falha no pull da imagem  | O `scanner_image` dele aponta para um registry sem a tag que aquela versão pina. [Copie-a](#a-imagem-do-scanner-não-é-espelhada)                                                                                                                                                                                                             |
