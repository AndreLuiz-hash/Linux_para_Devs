# Prática: Infraestrutura e Operação de Servidor Web Linux

Repositório da prática contínua e incremental da disciplina **Linux para Desenvolvedores Web**.

## 📁 Estrutura de Entrega das Práticas

Cada etapa da prática possui seu arquivo de respostas e reflexões dedicado:

- [pratica-01.md](pratica-01.md) — **Etapa 1:** Navegação, Sistema de Arquivos, Links e Limpeza

# Relatório da Prática 01 — Linux e Governança de Projeto

## Atividade 1: Análise Crítica — Navegação, Listagem e Links Simbólicos

### 1. Diferença entre `ls` comum e `ls -la` (e o que a flag `-a` mostrou)

No meu entendimento, o comando `ls` simples mostra apenas o básico: os nomes dos arquivos e pastas comuns que estão no diretório atual. Quando usamos o `ls -la`, a saída fica muito mais completa porque juntamos duas opções: o `-l` traz os detalhes técnicos de cada item (como permissões, dono, tamanho e data de modificação), enquanto o `-a` força o terminal a mostrar absolutamente tudo. Com essa flag `-a`, passaram a aparecer os arquivos e pastas ocultos — que no Linux são aqueles que começam com um ponto (`.`), como `.env`, `.gitignore` ou a pasta `.git`, além das referências ao diretório atual (`.`) e ao diretório anterior (`..`).

### 2. O que o `ln -s` fez e por que isso é padrão em deploys com zero downtime

O comando `ln -s backend/api current-api` criou um link simbólico (como se fosse um atalho avançado no Linux) chamado `current-api` que aponta diretamente para a pasta `backend/api`. Na prática de mercado, usar um link simbólico para indicar a versão ativa da aplicação é essencial para fazer atualizações sem derrubar o sistema (*zero downtime*). Isso acontece porque, em vez de substituir os arquivos enquanto os usuários estão usando a aplicação — o que causaria erros —, a equipe sobe a nova versão em uma pasta separada e apenas muda para onde o link `current-api` aponta. A troca é instantânea e, se der algum problema na versão nova, dá para apontar o link de volta para a pasta antiga em segundos, resolvendo o erro rapidamente.

---

## Atividade 2: Limpeza de Resíduos e Governança

### 1. Localização e remoção de arquivos `.tmp`
* **Comandos utilizados:**
  ```bash
  find . -type f -name "*.tmp"
  find . -type f -name "*.tmp" -delete
  ```
* **Raciocínio:** Como os arquivos `.tmp` estavam espalhados por subpastas (`temp_build.tmp`, `backend/temp_debug.tmp`, `logs/cache_antigo.tmp`), usar o `find` recursivamente a partir do diretório atual (`.`) filtrando por `-type f` e `-name "*.tmp"` garante que só arquivos temporários sejam alvo. Listar os arquivos antes de usar `-delete` evita apagar algo importante por engano.

### 2. Criação do arquivo `backend/.env` a partir do modelo
* **Comando utilizado:**
  ```bash
  cp config/env.template backend/.env
  ```
* **Raciocínio:** O comando `cp` copia o arquivo de referência (`config/env.template`) para o caminho esperado pela aplicação (`backend/.env`), preparando o ambiente ativo sem alterar o template original.

### 3. Configuração do `.gitignore`
* **Comando utilizado:**
  ```bash
  cat << 'EOF' >> .gitignore

  # Resíduos e governança (Atividade 2)
  *.tmp
  logs/*.log
  backend/.env
  EOF
  ```
* **Raciocínio:** Usar `>>` anexa as novas regras ao final do `.gitignore` existente sem apagar o que já estava configurado. Incluir `*.tmp` impede que novos arquivos temporários voltem ao repositório, `logs/*.log` evita versionar logs de execução e `backend/.env` protege credenciais e variáveis sensíveis de irem para o Git.

---

## Atividade 3: Filtros de Tempo e Tamanho no `find`

### 1. Arquivos modificados nos últimos 7 dias em `logs/`
* **Comando:**
  ```bash
  find logs/ -type f -mtime -7
  ```
* **Explicação:** Busco dentro da pasta `logs/`, filtro apenas arquivos (`-type f`) e aplico `-mtime -7` para listar somente os que foram modificados nos últimos 7 dias.

### 2. Diferença técnica entre `-mtime -7` e `-mtime +7`
* **`-mtime -7`:** seleciona arquivos modificados há **menos de 7** períodos de 24 horas (ou seja, dentro dos últimos 7 dias).
* **`-mtime +7`:** seleciona arquivos modificados há **mais de 7** períodos de 24 horas (arquivos mais antigos que esse prazo).
* A diferença está no sentido da comparação temporal: o sinal de `-` indica "menor que *n*" e o sinal de `+` indica "maior que *n*".

### 3. Filtro `-size` para arquivos com mais de 10 megabytes
* **Comando:**
  ```bash
  find logs/ -type f -mtime -7 -size +10M
  ```
* **Explicação:** O `+` indica tamanho maior que o valor informado e o `M` maiúsculo representa megabytes (no `find`, `M` é megabytes, enquanto `k` é kilobytes e `G` é gigabytes).

---

## Questão Complementar: Diferença entre `file` e `stat` no Ubuntu

### 1. Diferença entre os comandos `file` e `stat`

Na minha pesquisa, vi que os dois comandos olham para aspectos diferentes de um arquivo no Linux:
* **`file` (conteúdo e tipo):** analisa os bytes internos do arquivo para descobrir o que ele realmente é (por exemplo, uma imagem JPEG, um texto ASCII ou um script shell).
* **`stat` (metadados do sistema):** consulta os dados administrativos armazenados no *inode* e no sistema de arquivos, mostrando tamanho em bytes, permissões (`0644`, `0755`), dono/grupo (UID/GID), número do *inode* e as datas de acesso (`Access`), modificação (`Modify`) e alteração de status (`Change`).

### 2. Como o `file` identifica o tipo de um arquivo sem extensão

No Linux, a extensão no nome (como `.sh`, `.txt` ou `.jpg`) é apenas uma convenção visual e não define o formato real do arquivo. O comando `file` (usando a biblioteca `libmagic`) consegue identificar o tipo mesmo sem extensão analisando o próprio conteúdo:
* **Magic numbers (assinaturas nos primeiros bytes):** formatos binários têm sequências fixas de bytes logo no início. Uma imagem JPEG, por exemplo, começa com os bytes hexadecimais `FF D8 FF`, o que permite ao `file` reconhecê-la imediatamente.
* **Shebang (`#!`) em scripts executáveis:** se o arquivo começa com `#!` seguido do caminho de um interpretador (como `#!/bin/bash` ou `#!/usr/bin/env python3`), o `file` identifica que se trata de um script executável daquela linguagem.
* **Análise de caracteres (texto ASCII):** se não encontrar uma assinatura binária, o `file` verifica a faixa de bytes do conteúdo; se todos os caracteres pertencerem ao conjunto padrão imprimível ASCII (sem bytes nulos ou binários inválidos), ele classifica o arquivo como texto ASCII.

- [pratica-02.md](pratica-02.md) — **Etapa 2:** Permissões, Edição no Terminal e Pipeline Forense de Logs
# Relatório da Prática 02 — Hardening de Permissões, Edição e Análise de Logs

## Atividade 1: Hardening de Permissões e Análise Crítica

### 1. O que significa a máscara octal `600`

Na notação octal de permissões do Linux, leitura (`r`) vale `4`, escrita (`w`) vale `2` e execução (`x`) vale `1`. Quando somamos esses valores, o `6` (`4 + 2`) significa **leitura e escrita** (`rw-`), enquanto o `0` significa **nenhuma permissão** (`---`).

Com a máscara `600` aplicada ao arquivo:
* **Dono (`6` = `rw-`):** pode ler e alterar o conteúdo do arquivo.
* **Grupo (`0` = `---`):** não pode ler, escrever nem executar.
* **Outros (`0` = `---`):** não podem ler, escrever nem executar.

Na saída de `ls -l backend/.env`, isso aparece representado como `-rw-------`.

### 2. Por que `backend/.env` exige `600` em um servidor real

O arquivo `backend/.env` guarda segredos críticos da aplicação, como senhas de banco de dados, chaves de API, *tokens* e *secrets* de sessão. Em um servidor real — especialmente em ambientes multiusuário ou com vários serviços rodando com contas diferentes — restringir para `600` garante que apenas o usuário dono do arquivo consiga ler essas credenciais. Se usuários do mesmo grupo ou outras contas locais tivessem permissão de leitura, qualquer acesso indevido ou processo comprometido poderia vazar segredos de produção.

### 3. Por que `chmod 777` em diretórios web é uma falha crítica de segurança

A permissão `777` (`4 + 2 + 1` para todas as classes) libera **leitura, escrita e execução** para o dono, para o grupo e para qualquer outro usuário do sistema (`rwxrwxrwx`).

Em diretórios de uma aplicação web, isso é uma falha grave porque:
1. **Qualquer usuário ou processo local pode modificar ou apagar arquivos:** se outra conta ou serviço no servidor for comprometido, invasores conseguem alterar o código da aplicação, injetar *scripts* maliciosos ou corromper arquivos importantes.
2. **Facilita a persistência e execução de código:** pastas abertas para escrita sem controle facilitam o envio de *payloads* maliciosos e a adulteração de configurações.
3. **Quebra o princípio do menor privilégio:** diretórios da aplicação devem usar permissões restritas como `755` (`rwxr-xr-x`) ou `750` (`rwxr-x---`), nunca acesso irrestrito para todo o sistema.

---

## Atividade 2: Edição de Configurações no Terminal

Para atualizar as configurações da aplicação diretamente pelo terminal, utilizei o editor `nano` seguindo estes passos:

1. **Abertura do arquivo:** Executei `nano backend/.env` para abrir o arquivo de variáveis de ambiente no editor.
2. **Edição do conteúdo:** Naveguei com as setas do teclado até a diretiva da porta, alterei o valor para `PORT=8080` e, ao final do arquivo, adicionei a nova linha `MAX_REQUEST_LIMIT=100`.
3. **Salvamento e saída:** Pressionei **`Ctrl + O`** (*Write Out*) para gravar as alterações, confirmei o nome do arquivo pressionando **`Enter`** e, em seguida, utilizei **`Ctrl + X`** (*Exit*) para fechar o editor e voltar ao shell.
4. **Validação:** Executei `cat backend/.env` para conferir no terminal se as duas linhas haviam sido salvas corretamente.

---

## Atividade 3: Mineração Forense de Logs

### 1. Identificação de Ataque de Força Bruta (`401` em `/api/v1/login`)
* **Comando executado:**
  ```bash
  grep "/api/v1/login" logs/access.log | grep " 401 " | awk '{print $1}' | sort | uniq -c | sort -nr | head -n 1
  ```
* **Resultado obtido:** **[INSERIR QUANTIDADE] tentativas** vindas do IP **[INSERIR IP DO SEU TERMINAL]**.
* **Explicação do pipeline:**
  * `grep "/api/v1/login" logs/access.log`: filtra apenas as linhas de requisição direcionadas ao endpoint de login.
  * `grep " 401 "`: refina o filtro para manter somente as respostas com status HTTP `401` (não autorizado).
  * `awk '{print $1}'`: extrai apenas a primeira coluna de cada linha filtrada, que corresponde ao endereço IP de origem.
  * `sort`: ordena os IPs alfabeticamente para deixar os endereços iguais agrupados em sequência (pré-requisito para o `uniq`).
  * `uniq -c`: elimina duplicatas adjacentes e exibe a contagem (`-c`) de ocorrências de cada IP.
  * `sort -nr`: ordena o resultado numericamente (`-n`) e em ordem decrescente (`-r`), colocando o maior atacante no topo.
  * `head -n 1`: exibe apenas a primeira linha com o IP que fez mais tentativas.

### 2. Identificação de Falhas Críticas (HTTP `500`)
* **Comando executado:**
  ```bash
  grep -c " 500 " logs/access.log
  ```
* **Resultado obtido:** **[INSERIR TOTAL DE ERROS 500]** requisições.
* **Explicação:** O `grep` busca o código de status `500` cercado por espaços (evitando falsos positivos com tamanhos de resposta ou horários) e a flag `-c` contabiliza quantas linhas corresponderam ao filtro.

### 3. Geração de Relatório de IPs com Erros `4xx` e `5xx`
* **Comando executado:**
  ```bash
  grep -E " (4|5)[0-9]{2} " logs/access.log | awk '{print $1}' | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt
  ```
* **Explicação do pipeline:**
  * `grep -E " (4|5)[0-9]{2} " logs/access.log`: usa expressão regular estendida (`-E`) para filtrar todas as requisições cujo código HTTP comece com `4` (`400`–`499`) ou `5` (`500`–`599`).
  * `awk '{print $1}'`: isola o endereço IP de cada linha de erro.
  * `sort | uniq -c | sort -nr`: agrupa os IPs repetidos, contabiliza quantos erros cada um gerou e ordena do maior infrator para o menor.
  * `> logs/relatorio-incidentes.txt`: redireciona a saída padrão do pipeline diretamente para o arquivo de relatório solicitado.

---

## Atividade 4: Edição em Lote com `sed`

### 1. Alterando `PORT=8080` para `PORT=3000` com `sed -i`

Para fazer a substituição diretamente no arquivo sem abrir um editor interativo, eu utilizaria o comando:

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

* **`-i` (*in-place*):** faz o `sed` salvar a modificação diretamente no arquivo original em vez de apenas imprimir na tela.
* **`s/padrão/substituição/`:** comando de substituição (*substitute*), usando `^` e `$` para garantir que apenas a linha exata `PORT=8080` seja trocada por `PORT=3000`.

### 2. Por que `sed` é preferível a editores visuais em pipelines de CI/CD

Em esteiras de integração e entrega contínua (CI/CD), os comandos rodam em servidores ou contêineres automatizados sem interface humana (*headless*). Editores interativos como `nano` ou `vim` travariam o pipeline aguardando teclas de um usuário. O `sed` permite aplicar alterações de configuração de forma **não interativa, determinística e reproduzível** via script, garantindo velocidade e consistência em deploys automatizados.

---

## Questão Complementar: Risco de RCE em Diretórios de Upload e Mitigação no Ubuntu

### 1. Por que `chmod 777` em diretórios de *upload* gera risco de Execução Remota de Código (RCE)

Aplicar `chmod 777` em uma pasta de *upload* permite que **qualquer usuário local ou processo do sistema** leia, grave e execute arquivos ali dentro (`rwxrwxrwx`). Em um servidor web, se houver uma falha na validação dos arquivos enviados pela aplicação, um invasor pode fazer o *upload* de um *script* malicioso ou *webshell* (como `.php` ou `.sh`) para essa pasta. Como não há bloqueio de escrita nem de execução, o servidor web ou outro processo pode acabar executando esse arquivo remotamente no contexto do usuário do serviço, comprometendo o servidor.

### 2. Configuração recomendada de usuário, grupo e permissões octais

Para mitigar esse risco seguindo o princípio do menor privilégio no Ubuntu:
* **Usuário e grupo dedicados:** o diretório de *upload* deve pertencer ao usuário/grupo do serviço web ou da aplicação (por exemplo, `www-data:www-data` ou `appuser:www-data`), e não a usuários genéricos do sistema.
* **Permissões octais no diretório (`750` ou `770`):** usar `750` (`rwxr-x---`) quando apenas o dono precisa escrever e o grupo apenas ler, ou `770` (`rwxrwx---`) quando dono e grupo precisam gravar, bloqueando totalmente o acesso de "outros" (`0`).
* **Permissões nos arquivos enviados (`640` ou `644`):** remover qualquer bit de execução (`x`) dos arquivos dentro da pasta de *upload*, além de configurar o servidor web (Nginx/Apache) para não interpretar *scripts* dentro desse diretório.

- [pratica-03.md](pratica-03.md) — **Etapa 3:** Processos em Background, Gestão de PIDs e Diagnóstico de Recursos
# Relatório da Prática 03 — Processos, Diagnóstico de Hardware e Rede

## Atividade 1: Execução em Background e Encerramento Gracioso

### 1. O que os operadores `&` e `> logs/api.log 2>&1` realizaram

* **`> logs/api.log`:** redireciona a saída padrão (`stdout` — descritor `1`) do servidor Python para o arquivo `logs/api.log`, gravando os registros de funcionamento em arquivo em vez de imprimi-los na tela.
* **`2>&1`:** redireciona a saída de erro padrão (`stderr` — descritor `2`) para o mesmo destino da saída padrão (`&1`), fazendo com que mensagens de erro e exceções também sejam salvas dentro de `logs/api.log`.
* **`&` (ao final da linha):** envia a execução do processo para segundo plano (*background*), liberando o prompt do terminal imediatamente para que eu possa continuar digitando outros comandos enquanto a API continua rodando.

### 2. O que a variável especial `$!` capturou

A variável `$!` guarda o **PID (*Process ID*) do último processo iniciado em segundo plano (*background*)** na sessão atual do shell. Ao executar `echo $! > pids/api.pid`, o número de identificação exato do servidor `python3` recém-iniciado foi salvo dentro do arquivo `pids/api.pid` para permitir gerenciá-lo ou encerrá-lo posteriormente com precisão.

### 3. Diferença técnica entre `SIGTERM` (`kill -15`) e `SIGKILL` (`kill -9`)

* **`SIGTERM` (`kill -15`):** envia um pedido educado (gracioso) de encerramento ao processo. A aplicação consegue interceptar esse sinal e executar rotinas de limpeza antes de fechar — como concluir requisições HTTP em andamento, fechar conexões com o banco de dados, liberar arquivos abertos e gravar *buffers* pendentes.
* **`SIGKILL` (`kill -9`):** força o kernel do Linux a matar o processo imediatamente, sem dar nenhuma chance da aplicação interceptar o sinal ou fazer limpeza.
* **Por que evitar `kill -9` inicialmente em servidores web:** matar um servidor web direto com `kill -9` derruba conexões ativas no meio da resposta, pode corromper arquivos ou transações em andamento e deixa arquivos temporários, *locks* ou arquivos `.pid` órfãos no sistema. Por isso, o `SIGTERM` (`-15`) deve ser sempre a primeira opção, deixando o `SIGKILL` (`-9`) apenas como último recurso quando o processo travar e não responder.

## Atividade 2: Diagnóstico de Hardware e Portas de Rede

### 1. Auditoria de Memória RAM

* **Comando utilizado:**

  ```bash
  free -h
  ```

* **Resumo da saída obtida:**
  * **Total (`total`):** `[INSERIR VALOR DO SEU TERMINAL, ex: 7.7Gi]`
  * **Usada por processos (`used`):** `[INSERIR VALOR DO SEU TERMINAL, ex: 1.8Gi]`
  * **Buffers/Cache (`buff/cache`):** `[INSERIR VALOR DO SEU TERMINAL, ex: 2.1Gi]`
  * **Disponível (`available`):** `[INSERIR VALOR DO SEU TERMINAL, ex: 5.5Gi]`

* **Como interpretar os valores no Linux:** No Linux, memória livre parada é considerada recurso desperdiçado, então o kernel usa parte da RAM ociosa como *buffers* e *page cache* (`buff/cache`) para acelerar leituras de disco. Por isso, não se deve olhar apenas para a coluna `free`, mas sim para **`available`**, que indica quanto de RAM está realmente disponível para novas aplicações sem precisar recorrer ao *swap*, pois o cache pode ser liberado rapidamente pelo sistema quando necessário.

### 2. Auditoria de Armazenamento

* **Comando utilizado:**

  ```bash
  df -h /
  ```

* **Resumo da saída obtida:** A partição raiz (`/`) possui tamanho total de `[INSERIR TAMANHO]`, com `[INSERIR USADO]` ocupados, o que corresponde a **`[INSERIR %]`** de uso do disco.

### 3. Auditoria de Portas Ocupadas (Porta 8080)

* **Sequência executada:**

  ```bash
  python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
  echo $! > pids/api.pid
  ss -tulpn | grep :8080
  kill -15 $(cat pids/api.pid)
  ```

* **Resumo da saída obtida:** O comando `ss -tulpn | grep :8080` exibiu o *socket* em estado `LISTEN` na porta `0.0.0.0:8080` (ou `*:8080`), identificando explicitamente o processo **`python3`** associado ao respectivo **`pid=[INSERIR PID]`**. Em seguida, `kill -15 $(cat pids/api.pid)` encerrou o serviço graciosamente.

## Atividade 3: Métricas de Memória no `top` / `htop`

### 1. Diferença conceitual entre `VIRT`, `RES` e `SHR`

* **`VIRT` (*Virtual Image* / Memória Virtual):** representa todo o espaço de endereçamento virtual reservado pelo processo. Inclui código, dados, bibliotecas mapeadas, memória alocada mas ainda não utilizada fisicamente e eventuais áreas em *swap*. Costuma ser um número alto e não reflete o consumo real de RAM física.
* **`RES` (*Resident Size* / Memória Residente):** representa a quantidade exata de **memória RAM física** (não paginada para *swap*) que o processo está ocupando efetivamente naquele instante.
* **`SHR` (*Shared Memory* / Memória Compartilhada):** indica a parcela da memória residente (`RES`) que pode ser compartilhada com outros processos no sistema, como bibliotecas dinâmicas comuns (`.so`, por exemplo `libc`) mapeadas em memória por várias aplicações simultaneamente.

### 2. Qual métrica reflete com maior precisão a memória física ocupada

A métrica **`RES` (*Resident Size*)** é a que reflete com maior precisão quanto de memória RAM física o processo web (como Node.js ou Python) está consumindo de fato na máquina naquele momento, pois contabiliza apenas as páginas efetivamente carregadas na RAM, descartando reservas virtuais não utilizadas (`VIRT`).

## Atividade 4: Experimentação com IA — `kill -9`, `TIME_WAIT` e `Graceful Shutdown`

### 1. Análise da explicação técnica

Com a pesquisa feita com apoio da IA, ficou claro que o problema do `kill -9` (`SIGKILL`) vai além de simplesmente encerrar o processo: ele corta a execução no meio sem dar oportunidade para rotinas de limpeza. No protocolo TCP, o estado `TIME_WAIT` existe para evitar que pacotes atrasados da rede interfiram em novas conexões na mesma porta, e encerramentos abruptos com muitas conexões ativas podem deixar vários *sockets* nesse estado temporariamente. Já no banco de dados, como a aplicação não consegue fechar o *pool* de conexões ou enviar o comando de desconexão, o servidor de banco só percebe que o cliente caiu depois (via *TCP keepalive* ou *timeout*), mantendo sessões ou transações pendentes por algum tempo.

### 2. Principais pontos aprendidos

* **`kill -9` (`SIGKILL`) impede qualquer limpeza:** o kernel encerra o processo na hora e blocos `finally` ou *handlers* de sinal não são executados, podendo deixar conexões de banco abertas até o *timeout* do servidor.
* **Papel do estado `TIME_WAIT`:** protege conexões TCP futuras contra pacotes atrasados na rede, mas o acúmulo de *sockets* encerrados abruptamente pode dificultar o reinício imediato de serviços na mesma porta.
* **Funcionamento do *Graceful Shutdown* com `SIGTERM`:** ao capturar `SIGTERM` (e `SIGINT`) em Node.js ou Python, a aplicação deve primeiro parar de aceitar novas requisições (`server.close()` / `server.shutdown()`), aguardar as requisições em andamento terminarem, fechar os *pools* de conexão com bancos e filas, e só então encerrar o processo com código `0`.
* **Uso de *timeout* de segurança:** é boa prática definir um tempo limite máximo durante o encerramento gracioso para forçar a saída caso alguma conexão externa trave indefinidamente.

- [pratica-04.md](pratica-04.md) — **Etapa 4:** Conectividade de Rede, Aliases/Shell e Chaves SSH
# Relatório da Prática 04 — Diagnóstico HTTP, Shell Scripting e Governança SSH

## Atividade 1: Execução e Diagnóstico HTTP com Shell Scripting

### 1. Significado das principais informações retornadas pelo `curl -I`
A flag `-I` (`--head`) faz o `curl` enviar uma requisição HTTP `HEAD`, trazendo apenas os cabeçalhos de resposta sem baixar o corpo do arquivo. Os principais campos exibidos significam:

* **Código de status HTTP (ex.: `HTTP/1.0 200 OK`):** indica o resultado do processamento da requisição pelo servidor. O código `200 OK` confirma que o recurso (`api/server.js`) foi encontrado e está acessível; outros códigos comuns seriam `404 Not Found` (não encontrado) ou `500 Internal Server Error` (erro interno).
* **Servidor (`Server: SimpleHTTP/0.6 Python/3.x`):** identifica o software e a versão do servidor web que respondeu à requisição — no caso da prática, o módulo nativo `http.server` do Python.
* **Tipo de conteúdo MIME (`Content-Type: text/javascript` ou `application/javascript`):** informa ao cliente qual é o formato do dado retornado, permitindo que navegadores ou aplicações saibam como interpretar o conteúdo (além de cabeçalhos complementares como `Content-Length` com o tamanho em bytes e `Date` com o horário da resposta).

### 2. Para que serve o `~/.bashrc` e por que rodar `source ~/.bashrc`
* **Função do `~/.bashrc`:** é um script oculto localizado na pasta pessoal (`$HOME`) do usuário que é carregado automaticamente toda vez que uma nova sessão interativa do shell Bash é aberta. Ele serve para guardar personalizações persistentes, como variáveis de ambiente (`export APP_API_URL=...`), funções e atalhos (`alias check-api=...`).
* **Por que executar `source ~/.bashrc`:** quando adicionamos novas linhas ao arquivo com `echo ... >> ~/.bashrc`, o terminal que já está aberto não relê o arquivo sozinho. O comando `source ~/.bashrc` (ou `. ~/.bashrc`) força o shell atual a ler e executar imediatamente o conteúdo atualizado do arquivo na mesma sessão, tornando a variável `APP_API_URL` e o atalho `check-api` disponíveis na hora sem precisar fechar e reabrir o terminal.

---

## Atividade 2: Governança Criptográfica SSH

### 1. Comandos exatos executados no terminal

* **Etapa 1 — Geração do par de chaves Ed25519 sem senha:**
  ```bash
  mkdir -p ~/.ssh
  ssh-keygen -t ed25519 -C "deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""
  ```

* **Etapa 2 — Hardening de permissões na pasta `~/.ssh` e na chave privada:**
  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/id_ed25519_app
  chmod 644 ~/.ssh/id_ed25519_app.pub
  ```

* **Etapa 3 — Autorização da chave pública e ajuste de permissão:**
  ```bash
  cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
  chmod 600 ~/.ssh/authorized_keys
  ```

* **Etapa 4 — Auditoria da estrutura:**
  ```bash
  ls -la ~/.ssh
  ```

### 2. Fundamentação teórica das permissões octais aplicadas
* **Diretório `~/.ssh` com `700` (`drwx------`):** garante que apenas o usuário dono possa entrar (`x`), listar (`r`) e criar/remover arquivos (`w`) dentro da pasta de credenciais. Bloqueia completamente o acesso de outros usuários ou processos do sistema à estrutura SSH.
* **Chave privada `~/.ssh/id_ed25519_app` com `600` (`-rw-------`):** a chave privada funciona como a identidade secreta que prova quem somos ao servidor. Com `600`, somente o dono pode ler e alterar o arquivo; se grupo ou outros tivessem leitura (`644`, por exemplo), qualquer usuário local poderia copiar a chave e se passar pelo servidor de deploy, motivo pelo qual o próprio cliente OpenSSH recusa chaves com permissões abertas.
* **Arquivo `~/.ssh/authorized_keys` com `600` (`-rw-------`):** restringe a leitura e principalmente a escrita exclusivamente ao dono da conta. Se outro usuário tivesse permissão de escrita nesse arquivo, poderia injetar a própria chave pública ali e ganhar acesso remoto direto à conta sem precisar de senha.
* **Chave pública `~/.ssh/id_ed25519_app.pub` com `644` (`-rw-r--r--`):** por ser a parte pública do par criptográfico (destinada a ser compartilhada com servidores remotos), pode ter permissão de leitura (`4`) para grupo e outros, mantendo escrita (`6`) apenas para o dono.

---

## Atividade 3: Hardening do Daemon OpenSSH (`/etc/ssh/sshd_config`)

### 1. As 3 diretivas fundamentais de segurança no `sshd_config`
* **`PasswordAuthentication no`:** desabilita completamente o login via senha tradicional no servidor SSH, obrigando que toda autenticação ocorra exclusivamente por meio de chaves criptográficas (ou métodos multifator configurados).
* **`PermitRootLogin no`:** proíbe o login remoto direto como usuário `root`. Mesmo que um atacante descubra uma credencial, ele não consegue acessar o superusuário diretamente pela rede, obrigando a administração a entrar primeiro com um usuário comum e auditar privilégios via `sudo`.
* **`PubkeyAuthentication yes`:** habilita expressamente a autenticação baseada em par de chaves pública/privada (consultando o arquivo `~/.ssh/authorized_keys` do usuário), garantindo o método seguro e automatizável para administração e pipelines de CI/CD.

### 2. Por que deixar login e senha abertos na porta 22 expõe o servidor a força bruta e dicionário
Servidores expostos à internet com a porta `22` aberta são varridos continuamente por *bots* automatizados. Quando a autenticação por senha está ativa, esses scripts testam milhares de combinações de usuários comuns (como `root`, `admin`, `ubuntu`, `deploy`) e listas gigantescas de senhas vazadas ou fracas (*ataques de dicionário* e *força bruta*). Como senhas humanas costumam ser curtas ou previsíveis, basta uma única conta com senha fraca para comprometer o servidor. Já com chaves criptográficas (como Ed25519), a entropia é altíssima e matematicamente inviável de quebrar por adivinhação, tornando os ataques de dicionário ineficazes.

---

## Atividade 4: Experimentação com IA — Erro *"Permissions are too open"* no OpenSSH

### 1. Análise da explicação técnica
A análise da resposta da IA mostrou que o erro `WARNING: UNPROTECTED PRIVATE KEY FILE! / Permissions 0644 ... are too open` é uma trava intencional de segurança defensiva (*fail-safe*) embutida no código-fonte do cliente OpenSSH. Antes de usar uma chave privada, o cliente verifica os metadados do arquivo via chamadas de sistema (`stat`/`fstat`) e aborta a operação se detectar que o grupo ou outros usuários têm qualquer bit de permissão ativado (`mode & 077 != 0`). Isso impede que o administrador utilize sem perceber uma credencial cuja confidencialidade já pode ter sido comprometida por leitura indevida de terceiros no mesmo host.

### 2. Relação com o Princípio do Menor Privilégio
Essa regra é uma aplicação direta do **Princípio do Menor Privilégio**, segundo o qual um arquivo, processo ou usuário deve possuir apenas as permissões estritamente necessárias para cumprir sua função, e nada além disso:

* **Isolamento estrito da credencial:** a chave privada só precisa ser lida pelo próprio usuário dono dela (`600`), portanto conceder leitura (`644`) ou escrita/execução (`777`) ao grupo e a outros usuários é um privilégio excessivo e desnecessário.
* **Prevenção de escalonamento e movimento lateral:** em ambientes multiusuário ou servidores compartilhados, permissões frouxas permitiriam que uma conta comum comprometida lesse a chave privada de outro usuário e se movimentasse lateralmente para outros servidores de produção.
* **Segurança por padrão (*Fail-Closed*):** ao recusar a conexão até que o dono corrija o arquivo com `chmod 600`, o OpenSSH força o cumprimento do menor privilégio na prática, evitando exposição silenciosa de segredos.

- [pratica-05.md](pratica-05.md) — *(Opcional)* **Desafio 1:** Scripts Bash, Cron e Systemd
- [pratica-06.md](pratica-06.md) — *(Opcional)* **Desafio 2:** Firewall UFW e Harness de Execução para IA

---

## 🚀 Como Executar o Servidor Web

Com o ambiente pronto e variáveis configuradas:
```bash
# Iniciar a API em segundo plano na porta configurada:
python3 -m http.server 8080 --directory backend
# Ou com Node.js:
node backend/api/server.js
```
