## WSL

Docker utiliza WSL2 para emular uma distribuição Linux de forma mais eficiente do que uma máquina virtual convencional. <sup>[^1]</sup> Docker também é capaz de rodar em uma máquina virtual com Hyper-V, porém, as vantagens em consumo de recursos de hardware e velocidade de execução providas naturalmente por WSL convém às necessidades deste projeto. <sup>[^2]</sup> WSL é a maneira recomendada de rodar containers Docker nesse repositório.

O comando `wsl` está disponível por padrão no Windows 10 versão 2004 e superior (Build 19041 e superior) ou o Windows 11. Verifique a existência do comando utilizando um terminal como `cmd.exe` ou `powershell.exe`. Rode:

```batch
wsl --version
```

Você deve receber um output parecido com esse:

```
WSL version: 2.1.5.0
Kernel version: 5.15.146.1-2
WSLg version: 1.0.60
MSRDC version: 1.2.5105
Direct3D version: 1.611.1-81528511
DXCore version: 10.0.25131.1002-220531-1700.rs-onecore-base2-hyp
Windows version: 10.0.22621.3593
```

Caso contrário ou caso o comando não exista, acesse o guia oficial da Microsoft para [instalar e ativar WSL em versões mais antigas do Windows](https://learn.microsoft.com/pt-br/windows/wsl/install-manual).

Virtualização de hardware <sup>[^3]</sup> <sup>[^4]</sup> também é necessária e deve estar ativada por padrão caso seu hardware e versão do Windows suporte. Caso contrário, procure [ativá-la em sua BIOS](https://www.virtualmetric.com/blog/how-to-enable-hardware-virtualization) e [ativá-la em seu Windows](https://docs.docker.com/desktop/troubleshoot/topics/#virtualization). Localização de opções de configuração na interface da BIOS variam entre modelos e marcas de placa-mãe. É razoável procurar guias sobre como ativar virtualização de hardware (também conhecido como Hyper-V ou Intel VT) ou sobre navegar em geral na BIOS de sua placa-mãe em específico.

> [!NOTE]
> Atualizações para o WSL chegam através do Windows Update. É possível checar manualmente por atualizações.

### Requisitos mínimos

- WSL 1.1.3.0
- Windows 11 21H2 ou Windows 10 21H2
- Virtualização de hardware <sup>[^3]</sup> <sup>[^4]</sup>

### Configurar

Tenha certeza de estar utilizando versão 2 do kernel WSL:

```batch
wsl --set-default-version 2
```

> [!IMPORTANT]
> Não é necessário instalar uma distribuição Linux manualmente.

> [!IMPORTANT]
> É possível integrar docker com outras distribuições instaladas e rodar comandos Docker a partir delas, mas isso não é recomendado. Transferir dados e arquivos é consideravelmente mais rápido a partir do Windows.

## Docker

Docker Desktop vai configurar todo o ambiente e disponibilizar uma interface para inspecionar containers, imagens e volumes.

Baixe e instale o [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/). Depois, reinicie seu computador.

### Criar imagem Backend

Antes de criar a imagem, decida o que quer testar. Depois, abra um terminal no mesmo diretório onde está o `docker-compose.yml` e execute:

```batch
docker compose build backend
```

#### Produção

Para produção, docker vai baixar uma cópia fresca do repósitotório. Em `docker-compose.yml` você deve especificar a imagem `prod` além do seu repositório e a branch relevante.

```yaml
services:
  backend:
    build:
      # Relevante:
      target: prod
      args:
        REPO: <repositorio>
        BRANCH: <branch>
```

#### Desenvolvimento

Os arquivos na imagem de desenvolvimento são copiados localmente, portanto, especificar um repositório e uma branch não produz efeito algum. `.dockerignore` especifica quais arquivos não devem ser copiados. Atualmente apenas os diretórios `frontend/` e `backend/` são inclusos.

```yaml
services:
  backend:
    build:
      # Relevante:
      target: dev
```

### Identificar imagens

Sempre que você criar uma versão nova da imagem ela terá o nome definido em `services.backend.image`, porém, imagens anteriores não são apagadas. Liste as imagens salvas com o comando:

```batch
docker images
```

Após multiplas builds, sua lista de imagens vai se parecer com isso:

```
REPOSITORY           TAG       IMAGE ID       CREATED          SIZE
apam-backend         latest    e28448f914b5   13 seconds ago   133MB
<none>               <none>    33fb300ff1bc   25 hours ago     133MB
<none>               <none>    364b43bf32e2   2 days ago       133MB
...
mysql                5.6       dd3b2a5dcb48   2 years ago      303MB
```

`IMAGE ID` é o identificador único de cada imagem. `REPOSITORY` e `TAG` são definidos pelo usuário para identificar a imagem em um repositórios de imagens como Docker Hub; servem para identificar a imagem que deseja usar na hora de rodar um container ou simplesmente ler mais facilmente, mas não têm nenhum significado em particular para o ciclo de desenvolvimento ou testes.

Se quiser identificar facilmente diversas versões de um container, você pode especificar o nome da imagem antes de criá-la, em `docker-compose.yml`, ou depois, na linha de comando.

```yaml
services:
  backend:
    # Vai CRIAR a imagem com esse nome
    image: minha-imagem:1.7.10
```

ou

```batch
# Vai NOMEAR uma imagem existente
docker image tag <id-da-imagem> <repository>:<tag>

# Exemplo:
docker image tag 33fb300ff1bc minha-imagem:1.7.10
```

Independente de como escolha nomear uma imagem, o nome da imagem que deseja usar para rodar o container **deve** ser especificado em `services.backend.image`.

```yaml
services:
  backend:
    # Vai RODAR o container com essa imagem
    image: minha-imagem:1.7.10
```

### Secrets

Secrets são dados (geralmente strings) gerenciados pelo usuário local e que devem ser utilizados durante a execução do container, mas que não podem ser expostos ou publicados.

Estes são os secrets que **devem** existir para que os containers de **banco de dados** funcionem:

- `docker/db/secrets/username`: Nome do usuário criado caso seja a primeira vez iniciando
- `docker/db/secrets/passwd`: Senha do usuário criado caso seja a primeira vez iniciando
- `docker/db/secrets/root-passwd`: Senha do usuário root (administrador/mestre)
- `docker/db/secrets/default-db-name`: Nome do banco de dados padrão

Para criar secrets simplesmente crie os arquivos citados ou copie outros para os mesmos locais com exatamente os mesmos nomes. Caso for preencher os secrets com um editor de texto tome cuidado com ferramentas de formatação e caracteres invisíveis, pois, espaços em branco e novas linhas importam; docker não faz nenhum tipo de processamento nesses arquivos, da forma que estão salvos é como o serão entregues dentro do container, e dependendo do contexto, a aplicação que vai se alimentar desses arquivos também não vai fazer nenhuma tranformação ou teste, portanto senhas podem conter espaços e novas linhas (`\n` ou _Enter_).

### Subir localmente

Com a imagem do seu backend pronta, continue no diretório onde está `docker-compose.yml` e rode esse comando para subir todos os serviços:

```batch
docker compose up -d
```

> [!IMPORTANT]
> A flag `-d` vai executar os containers em segundo plano; caso contrário, fechar o terminal vai interrompê-los e deletá-los.

### Docker Desktop

Confira o [guia oficial](https://docs.docker.com/desktop/use-desktop/) de como navegar no Docker Desktop.

***

<!-- Linking -->

[^1]: https://docs.docker.com/desktop/wsl/
[^2]: https://docs.docker.com/desktop/install/windows-install/
[^3]: https://docs.docker.com/desktop/troubleshoot/topics/#virtualization
[^4]: https://www.virtualmetric.com/blog/how-to-enable-hardware-virtualization

<!-- Indexing -->

`^1`: https://docs.docker.com/desktop/wsl/

`^2`: https://docs.docker.com/desktop/install/windows-install/

`^3`: https://docs.docker.com/desktop/troubleshoot/topics/#virtualization

`^4`: https://www.virtualmetric.com/blog/how-to-enable-hardware-virtualization