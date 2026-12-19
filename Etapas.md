# Projeto: indivíduo artificial em um mundo 2D

## Objetivo

Construir, de forma incremental, um personagem 2D com identidade
própria, personalidade, história anterior, memória persistente e
capacidade de conversar e agir autonomamente em um pequeno mundo
simulado.

O projeto deverá funcionar **completamente offline depois da instalação
e do download dos modelos e dependências**. O modelo de linguagem será
executado localmente; o jogo, o backend e as memórias também ficarão no
computador.

## Hardware de desenvolvimento

Máquina informada:

-   **Notebook:** Lenovo IdeaPad Slim 3 15AMN8
-   **Processador:** AMD Ryzen 5 7520U (4 núcleos / 8 threads)
-   **Memória:** 16 GB RAM
-   **GPU:** AMD Radeon 610M integrada
-   **Armazenamento:** SSD de 512 GB
-   **Sistema:** Lux 2 (Bellatrix), 64 bits, Linux

### Consequências para o projeto

-   Começar com um modelo pequeno, preferencialmente Qwen3 4B em
    quantização Q4, e medir o desempenho real.
-   Planejar inicialmente a inferência pela CPU. A aceleração da Radeon
    610M poderá ser investigada depois, sem depender dela.
-   Fechar programas desnecessários durante os testes de inferência.
-   Não começar com modelos de 8B ou maiores: podem funcionar com
    limitações, mas a RAM disponível também será usada pelo Linux,
    Godot, Python e contexto do modelo.
-   Evitar chamadas constantes ao modelo. Movimento, relógio,
    necessidades simples e outras rotinas devem ser simulados pelo
    código convencional.

> Os requisitos e o desempenho variam conforme a versão do modelo,
> quantização, tamanho do contexto e configuração do Ollama. Os testes
> no próprio notebook serão o critério decisivo.

------------------------------------------------------------------------

# Visão geral da arquitetura

``` text
Projeto/
├── godot/                 # Mundo 2D, personagem e interface
├── backend/               # Lógica do indivíduo artificial
│   ├── api/               # Endpoints HTTP locais
│   ├── ai/                # Comunicação com o modelo e prompts
│   ├── character/         # Identidade, personalidade e estado
│   ├── memory/            # Memória e recuperação de lembranças
│   └── simulation/        # Relógio, necessidades e rotina
├── data/
│   ├── character_profile.json
│   └── memories.db
├── tests/
├── .env                   # Configurações locais, se necessárias
└── README.md
```

Fluxo principal:

``` text
Godot
  │ mensagem / evento
  ▼
Backend Python
  ├── consulta identidade e estado
  ├── recupera memórias relevantes
  ├── prepara a solicitação
  ▼
Ollama (servidor local)
  ├── executa o modelo de linguagem
  ▼
Backend Python
  ├── valida a resposta
  ├── atualiza estado e memória, quando apropriado
  ▼
Godot
  └── exibe diálogo ou executa ação permitida
```

O Godot não deve acessar diretamente o modelo nem conter lógica de
memória complexa. O backend será responsável por organizar o
comportamento do personagem.

------------------------------------------------------------------------

# Etapa 0 --- Organizar pasta e projeto

### 0.1. Inicializar o Git:

``` bash
git init
```

Criar um `.gitignore` para não versionar ambientes virtuais, bancos de
dados de execução, caches ou arquivos locais sensíveis.

Exemplo:

``` gitignore
.venv/
__pycache__/
*.pyc
.env
data/memories.db
.ollama/
```

O perfil inicial do personagem e arquivos de configuração não sensíveis
podem ser versionados. Não colocar senhas, tokens ou dados privados no
repositório.

### 0.2. Definir uma regra de desenvolvimento

Cada etapa deve terminar com algo que funcione e possa ser testado. Não
avançar para memória complexa, autonomia ou animações elaboradas
enquanto o teste da etapa atual não estiver funcionando.

**Resultado esperado:** pasta do projeto criada, Git inicializado e
informações básicas do ambiente registradas.

------------------------------------------------------------------------

# Etapa 1 --- Instalar e testar o modelo local

## 1.1. Instalar o Ollama

Consultar a instalação oficial para Linux:

https://ollama.com/download/linux

Depois da instalação, verificar:

``` bash
ollama --version
```

Verificar se o serviço está funcionando:

``` bash
ollama list
```

Se necessário, iniciar o serviço conforme as instruções da instalação.
Não presumir que o nome ou o gerenciamento do serviço será igual em
todas as distribuições.

## 1.2. Baixar um modelo inicial

Começar pelo Qwen3 4B:

``` bash
ollama pull qwen3:4b
```

A disponibilidade exata de tags e quantizações pode mudar. Conferir a
biblioteca oficial:

https://ollama.com/library/qwen3

O download exige internet. Depois de baixado, o modelo poderá ser
executado localmente.

## 1.3. Fazer o primeiro teste no terminal

``` bash
ollama run qwen3:4b
```

Testar mensagens como:

-   "Explique quem você é."
-   "Responda em português brasileiro."
-   "Você prefere conversar sobre literatura ou astronomia? Explique sua
    escolha."
-   "Imagine que somos conhecidos há algum tempo. Como você se
    comportaria?"

Esses testes não definem ainda a personalidade final. Servem para
verificar se o modelo inicia, responde em português e mantém uma
conversa básica.

Sair da sessão conforme a interface do Ollama indicar.

## 1.4. Medir o consumo e o desempenho

Enquanto o modelo estiver carregado, observar o uso de memória:

``` bash
free -h
```

Se disponível, instalar/usar um monitor de processos, por exemplo:

``` bash
top
```

Também é possível verificar o estado dos modelos carregados:

``` bash
ollama ps
```

Anotar:

-   tempo até começar a primeira resposta;
-   velocidade aproximada de geração;
-   memória utilizada;
-   se o notebook aquece ou reduz o desempenho;
-   se o sistema continua responsivo.

Fazer testes com mensagens curtas e longas. Repetir os testes depois de
fechar programas desnecessários.

## 1.5. Critério para concluir a etapa

Prosseguir quando:

-   o modelo inicia sem erros;
-   responde em português de forma aceitável;
-   o notebook não fica inutilizável durante a geração;
-   a latência é tolerável para uma conversa.

Se ficar lento ou consumir memória demais, testar um modelo menor antes
de alterar o restante do projeto.

**Resultado esperado:** um modelo local funcionando pelo terminal, sem
depender de uma API externa.

------------------------------------------------------------------------

# Etapa 2 --- Criar um teste de comunicação Python ↔ Ollama

Antes de criar o jogo, verificar se Python consegue enviar uma mensagem
ao modelo local.

## 2.1. Criar um ambiente virtual

Na pasta principal:

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

Atualizar o instalador de pacotes:

``` bash
python -m pip install --upgrade pip
```

Instalar inicialmente o cliente HTTP:

``` bash
pip install requests
```

Registrar as dependências:

``` bash
pip freeze > requirements.txt
```

## 2.2. Criar um script mínimo

Criar `backend_test.py`:

``` python
import requests

url = "http://localhost:11434/api/chat"

dados = {
    "model": "qwen3:4b",
    "messages": [
        {
            "role": "user",
            "content": "Olá! Responda em português brasileiro."
        }
    ],
    "stream": False
}

resposta = requests.post(url, json=dados, timeout=180)
resposta.raise_for_status()

resultado = resposta.json()
print(resultado["message"]["content"])
```

Executar:

``` bash
python backend_test.py
```

O endereço `localhost` indica que a solicitação está sendo feita ao
próprio computador. A porta `11434` é a porta padrão da API local do
Ollama.

## 2.3. Entender o que acabou de acontecer

-   Python construiu uma mensagem.
-   `requests.post` enviou essa mensagem ao Ollama.
-   Ollama executou o modelo.
-   A resposta voltou em formato JSON.
-   Python extraiu o texto produzido pelo modelo.

Nesse teste, a internet não é necessária, desde que o serviço e o modelo
já estejam instalados.

## 2.4. Separar a comunicação em uma função

Depois que o teste funcionar, criar uma função reutilizável, por
exemplo:

``` python
def conversar(mensagens):
    ...
```

Ela deverá receber uma lista de mensagens e devolver o texto gerado.
Mais tarde, essa função ficará em `backend/ai/model_client.py`.

**Resultado esperado:** um programa Python independente consegue
conversar com o modelo local.

------------------------------------------------------------------------

# Etapa 3 --- Criar a estrutura inicial do backend

Agora o teste isolado será transformado em um pequeno serviço
organizado.

## 3.1. Instalar as bibliotecas

Com o ambiente virtual ativado:

``` bash
pip install fastapi uvicorn requests pydantic
pip freeze > requirements.txt
```

Função de cada biblioteca:

-   **FastAPI:** cria uma interface HTTP para o jogo conversar com
    Python.
-   **Uvicorn:** executa o servidor FastAPI.
-   **Requests:** comunica-se com o Ollama.
-   **Pydantic:** valida os dados recebidos e produzidos.

## 3.2. Criar a estrutura de pastas

``` bash
mkdir -p backend/api
mkdir -p backend/ai
mkdir -p backend/character
mkdir -p backend/memory
mkdir -p backend/simulation
mkdir -p data
mkdir -p tests
```

Criar arquivos iniciais:

``` text
backend/
├── main.py
├── api/
│   └── routes.py
├── ai/
│   └── model_client.py
├── character/
│   ├── identity.py
│   └── state.py
├── memory/
│   └── database.py
└── simulation/
    └── clock.py
```

## 3.3. Criar o primeiro endpoint

Criar um endpoint `POST /chat` que:

1.  recebe uma mensagem de texto;
2.  valida se a mensagem não está vazia;
3.  envia a mensagem ao módulo `model_client`;
4.  recebe a resposta do modelo;
5.  devolve um JSON ao solicitante.

Exemplo de contrato:

``` json
{
  "message": "Olá, como você está?"
}
```

Resposta esperada:

``` json
{
  "reply": "Estou bem. E você?"
}
```

Executar o backend:

``` bash
uvicorn backend.main:app --reload
```

O endereço local será:

``` text
http://127.0.0.1:8000
```

A documentação interativa do FastAPI normalmente estará em:

``` text
http://127.0.0.1:8000/docs
```

## 3.4. Testar sem Godot

Usar a documentação `/docs` ou outro cliente HTTP para enviar uma
mensagem.

Não integrar o Godot antes de confirmar que o backend responde
corretamente.

**Resultado esperado:** um servidor Python local recebe uma mensagem e
devolve a resposta do modelo.

------------------------------------------------------------------------

# Etapa 4 --- Definir a identidade e a personalidade do personagem

O personagem não deve depender apenas de uma instrução genérica como
"seja uma pessoa simpática". Sua identidade precisa ser definida de
forma estruturada.

## 4.1. Criar o arquivo de perfil

Criar `data/character_profile.json`.

Estrutura inicial sugerida:

``` json
{
  "identity": {
    "name": "Nome do personagem",
    "age": 24,
    "occupation": "Ocupação",
    "origin": "Local de origem"
  },
  "biography": {
    "childhood": "Descrição da infância",
    "education": "Histórico educacional",
    "important_events": [],
    "current_life": "Situação atual"
  },
  "personality": {
    "traits": [
      "curioso",
      "observador",
      "reflexivo"
    ],
    "strengths": [],
    "difficulties": [],
    "communication_style": "Descrição da forma de falar"
  },
  "interests": [],
  "values": [],
  "goals": [],
  "boundaries": []
}
```

Os dados acima são apenas uma estrutura de exemplo. A biografia e as
características definitivas ainda precisam ser criadas.

## 4.2. Diferenciar identidade, personalidade e estado

-   **Identidade:** quem o personagem é, seus dados básicos e sua
    história.
-   **Personalidade:** tendências relativamente estáveis, preferências e
    estilo de comunicação.
-   **Estado:** como ele está neste momento, incluindo humor, energia e
    situação atual.
-   **Memória:** acontecimentos e informações que ele adquiriu ao longo
    da simulação.
-   **Objetivos:** coisas que ele tenta alcançar.

Não misturar essas informações em um único texto enorme.

## 4.3. Criar um prompt de sistema

Criar `backend/ai/prompts.py`.

O prompt deverá orientar o modelo a:

-   falar como o personagem definido no perfil;
-   respeitar sua biografia;
-   não inventar lembranças como se fossem fatos confirmados;
-   diferenciar aquilo que sabe daquilo que apenas supõe;
-   manter o estilo de comunicação;
-   reconhecer quando não sabe alguma coisa;
-   não afirmar que possui experiências reais fora da simulação.

## 4.4. Testar a personalidade

Fazer perguntas diferentes ao personagem:

-   "Conte um pouco sobre sua infância."
-   "O que você gosta de fazer quando está sozinho?"
-   "O que você pensa sobre amizade?"
-   "Você costuma confiar facilmente nas pessoas?"
-   "O que gostaria de mudar na sua vida?"

Repetir algumas perguntas em sessões diferentes e observar se as
respostas respeitam a mesma identidade.

**Resultado esperado:** o modelo responde como um personagem definido, e
não como um assistente genérico.

------------------------------------------------------------------------

# Etapa 5 --- Construir o primeiro protótipo visual no Godot

Somente depois do backend e da personalidade funcionarem, começar a
integração com o jogo.

## 5.1. Criar o projeto

Instalar/abrir Godot 4 e criar um projeto 2D.

Estrutura sugerida:

``` text
godot/
├── scenes/
│   ├── main.tscn
│   ├── world.tscn
│   └── character.tscn
├── scripts/
│   ├── character_controller.gd
│   ├── dialogue_interface.gd
│   └── backend_client.gd
└── assets/
```

## 5.2. Criar uma cena principal

A cena principal deverá conter:

-   um cenário simples;
-   o personagem;
-   uma interface de diálogo;
-   um campo para escrever mensagens;
-   um botão para enviar.

Não é necessário criar animações elaboradas nesse momento. Um personagem
provisório pode ser representado por um sprite simples.

## 5.3. Criar a interface de diálogo

A interface deverá:

1.  permitir digitar uma mensagem;
2.  enviar a mensagem ao backend;
3.  indicar que o personagem está processando;
4.  exibir a resposta recebida;
5.  permitir enviar outra mensagem.

## 5.4. Conectar o Godot ao FastAPI

Utilizar o nó `HTTPRequest` do Godot.

O Godot enviará uma requisição para:

``` text
http://127.0.0.1:8000/chat
```

O backend devolverá um JSON com a resposta.

O Godot deverá interpretar o JSON e atualizar a interface.

## 5.5. Tratar erros

Prever situações como:

-   backend desligado;
-   Ollama desligado;
-   modelo ainda não carregado;
-   demora excessiva na resposta;
-   resposta inválida;
-   campo de mensagem vazio.

**Resultado esperado:** digitar uma mensagem dentro do jogo e receber a
resposta do personagem, usando exclusivamente o modelo local.

------------------------------------------------------------------------

# Etapa 6 --- Criar memória persistente com SQLite

Até aqui, o personagem terá identidade, mas ainda não terá uma memória
organizada de suas experiências.

## 6.1. Criar o banco de dados

Utilizar SQLite, que já possui suporte na biblioteca padrão do Python.

Criar `data/memories.db` durante a execução, sem versionar o banco de
dados no Git.

## 6.2. Começar com uma tabela de memórias

Estrutura conceitual:

``` sql
CREATE TABLE memories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    content TEXT NOT NULL,
    category TEXT NOT NULL,
    importance REAL DEFAULT 0.5,
    created_at TEXT NOT NULL
);
```

Categorias iniciais possíveis:

-   `episodic`: acontecimentos específicos;
-   `semantic`: informações e conhecimentos;
-   `relationship`: informações sobre relações;
-   `preference`: preferências e gostos.

## 6.3. Criar operações básicas

Implementar funções separadas para:

-   registrar uma memória;
-   listar memórias;
-   consultar uma memória por identificador;
-   pesquisar memórias por categoria;
-   excluir uma memória;
-   atualizar sua importância.

## 6.4. Decidir o que merece ser lembrado

Não salvar automaticamente cada frase da conversa.

O backend deverá identificar possíveis memórias, considerando:

-   relevância para a identidade;
-   importância do acontecimento;
-   possibilidade de ser útil no futuro;
-   repetição ou confirmação da informação.

Uma informação inferida pelo modelo não deve ser registrada como fato
confirmado sem validação.

## 6.5. Recuperar lembranças antes de responder

Quando o usuário enviar uma mensagem:

1.  identificar o assunto;
2.  pesquisar memórias potencialmente relacionadas;
3.  selecionar um pequeno conjunto de lembranças;
4.  incluir essas lembranças na solicitação ao modelo;
5.  produzir a resposta;
6.  avaliar se surgiu uma nova memória importante.

No começo, a pesquisa pode ser feita por palavras-chave e categorias.
Não é necessário implementar embeddings ou banco vetorial imediatamente.

## 6.6. Testar a persistência

Exemplo:

1.  contar ao personagem uma informação importante;
2.  encerrar o backend;
3.  iniciar novamente;
4.  perguntar sobre aquela informação;
5.  verificar se a memória foi recuperada do SQLite.

**Resultado esperado:** o personagem consegue lembrar informações
relevantes mesmo depois de o jogo ser fechado.

------------------------------------------------------------------------

# Etapa 7 --- Criar estado emocional e necessidades

A personalidade deve ser relativamente estável, enquanto o estado
emocional pode mudar conforme os acontecimentos.

## 7.1. Definir variáveis de estado

Começar com poucas variáveis:

``` json
{
  "mood": "neutro",
  "energy": 0.8,
  "stress": 0.2,
  "social_need": 0.5,
  "current_activity": "descansando"
}
```

Os valores numéricos podem variar de 0 a 1.

## 7.2. Definir regras de atualização

Exemplos:

-   descansar aumenta energia;
-   passar muito tempo sem interação pode aumentar a necessidade social;
-   uma situação desagradável pode aumentar o estresse;
-   uma atividade agradável pode melhorar o humor.

Essas mudanças devem ser calculadas pelo Python, e não depender
exclusivamente de uma resposta textual do modelo.

## 7.3. Informar o estado ao modelo

O estado atual poderá ser incluído no contexto enviado ao modelo.

Exemplo:

> O personagem está cansado, um pouco ansioso e deseja descansar.
> Considere essas condições ao responder.

## 7.4. Evitar mudanças arbitrárias

O modelo pode sugerir uma alteração emocional, mas o backend deve
aplicar regras e limites.

**Resultado esperado:** as respostas passam a refletir o estado atual do
personagem, sem alterar arbitrariamente sua personalidade.

------------------------------------------------------------------------

# Etapa 8 --- Criar um pequeno mundo e atividades

O personagem precisa ter um ambiente no qual possa existir.

## 8.1. Criar um mapa simples

Começar com:

-   um cômodo;
-   uma cama;
-   uma mesa;
-   uma cadeira;
-   uma estante;
-   uma porta.

Não construir uma cidade inteira.

## 8.2. Criar atividades locais

Implementar algumas ações no Godot:

-   caminhar;
-   sentar;
-   dormir;
-   ler;
-   observar um objeto;
-   conversar.

Essas ações devem ser executadas por código convencional.

## 8.3. Separar decisão de execução

O modelo pode sugerir:

``` json
{
  "action": "read",
  "target": "bookshelf",
  "reason": "Quero passar algum tempo lendo."
}
```

O backend verifica se a ação é permitida e se o alvo existe. Só então
envia a instrução ao Godot.

Nunca executar código arbitrário produzido pelo modelo.

## 8.4. Criar uma lista de ações permitidas

Começar com uma lista fechada:

-   `walk`
-   `sit`
-   `sleep`
-   `read`
-   `observe`
-   `talk`

Se o modelo sugerir uma ação inexistente, o backend deverá rejeitá-la ou
solicitar outra decisão.

**Resultado esperado:** o personagem consegue realizar algumas
atividades dentro do cenário.

------------------------------------------------------------------------

# Etapa 9 --- Implementar autonomia limitada

Essa etapa transforma o personagem de um sistema que apenas responde em
um indivíduo simulado que também toma iniciativas.

## 9.1. Criar um relógio de simulação

O backend deverá acompanhar:

-   horário;
-   passagem dos minutos;
-   período do dia;
-   duração das atividades.

Não é necessário consultar o modelo para avançar o relógio.

## 9.2. Criar uma rotina básica

Exemplo de rotina inicial:

-   manhã: acordar e tomar café;
-   tarde: estudar ou ler;
-   noite: descansar ou conversar.

A rotina deve ser flexível, não uma sequência rígida.

## 9.3. Criar eventos que possam provocar decisões

Exemplos:

-   energia muito baixa;
-   usuário iniciar uma conversa;
-   terminar uma atividade;
-   surgir um acontecimento no ambiente;
-   personagem ficar muito tempo sem fazer determinada atividade.

## 9.4. Consultar o modelo apenas quando necessário

O modelo poderá decidir entre atividades permitidas quando ocorrer um
evento relevante.

Não executar uma solicitação ao modelo a cada frame, segundo ou pequeno
movimento.

## 9.5. Criar um registro de acontecimentos

Salvar eventos importantes, por exemplo:

-   iniciou uma atividade;
-   terminou de ler um livro;
-   conversou com o usuário;
-   conheceu um novo personagem;
-   alterou um objetivo.

**Resultado esperado:** o personagem mantém uma rotina simples e toma
algumas iniciativas sem precisar receber uma mensagem a cada momento.

------------------------------------------------------------------------

# Etapa 10 --- Melhorar a memória e a continuidade

Quando a memória básica estiver funcionando, melhorar a recuperação e a
organização.

## 10.1. Criar resumos de conversas

Ao final de uma conversa ou sessão, produzir um resumo curto contendo:

-   assuntos importantes;
-   informações novas;
-   acontecimentos;
-   compromissos;
-   possíveis mudanças de relacionamento.

## 10.2. Separar memória de curto e longo prazo

-   **Contexto imediato:** mensagens recentes necessárias para continuar
    a conversa.
-   **Memória episódica:** acontecimentos específicos.
-   **Memória semântica:** fatos e conhecimentos consolidados.
-   **Memória de relacionamento:** histórico e informações sobre pessoas
    importantes.

## 10.3. Evitar contradições

Quando uma informação nova contradisser uma memória antiga:

1.  verificar se a informação antiga era uma hipótese ou um fato;
2.  verificar se a informação nova é confiável;
3.  registrar a mudança, se necessário;
4.  preservar o histórico quando for importante.

Não apagar automaticamente uma lembrança só porque uma resposta nova a
contradiz.

## 10.4. Controlar o tamanho do contexto

Não enviar todo o banco de dados ao modelo.

Selecionar apenas:

-   identidade;
-   instruções de personalidade;
-   estado atual;
-   mensagens recentes;
-   poucas memórias relevantes.

**Resultado esperado:** continuidade mais consistente sem consumir
memória e processamento desnecessários.

------------------------------------------------------------------------

# Etapa 11 --- Testes de qualidade do personagem

Criar uma lista fixa de testes e executá-la sempre que alterar o prompt,
o modelo ou o sistema de memória.

## 11.1. Teste de identidade

Perguntar sobre nome, idade, ocupação e história.

Verificar se o personagem responde de maneira consistente.

## 11.2. Teste de memória

Contar algo importante, reiniciar o programa e perguntar novamente.

Verificar se o sistema recupera a informação correta.

## 11.3. Teste de personalidade

Fazer perguntas sobre assuntos diferentes e observar se o estilo de
comunicação permanece reconhecível.

## 11.4. Teste de contradição

Apresentar uma informação que contradiga a biografia.

Verificar se o personagem respeita o perfil ou identifica a
inconsistência.

## 11.5. Teste de autonomia

Deixar o personagem sem interação por algum tempo.

Verificar se a rotina continua sem chamadas excessivas ao modelo.

## 11.6. Teste de falhas

Desligar o Ollama, interromper o backend e enviar dados inválidos.

Verificar se o jogo apresenta erros controlados em vez de travar.

------------------------------------------------------------------------

# Etapa 12 --- Melhorias futuras

Não implementar estas funcionalidades antes de o protótipo básico estar
estável.

-   Mais personagens com identidades próprias.
-   Relacionamentos entre personagens.
-   Sistema de confiança, amizade e conflito.
-   Memória semântica com embeddings e busca vetorial.
-   Reconhecimento de imagens do ambiente.
-   Voz sintetizada para o personagem.
-   Reconhecimento de voz do usuário.
-   Animações que correspondam ao estado emocional.
-   Personalidades com desenvolvimento gradual.
-   Eventos e acontecimentos gerados pelo próprio mundo.
-   Comparação de diferentes modelos locais.
-   Otimização da inferência e investigação de aceleração pela GPU AMD.

------------------------------------------------------------------------

# Ordem prática de execução

A sequência recomendada é:

    Ordem Entrega verificável
  ------- ----------------------------------------
        0 Ambiente e repositório preparados
        1 Ollama e modelo local funcionando
        2 Python conversa com o modelo
        3 Backend FastAPI responde a mensagens
        4 Perfil e personalidade definidos
        5 Godot exibe uma conversa real
        6 Memórias persistem no SQLite
        7 Estado emocional influencia respostas
        8 Personagem executa atividades no mundo
        9 Rotina e decisões autônomas básicas
       10 Memória de longo prazo e resumos
       11 Testes de consistência e falhas
       12 Expansões e melhorias

## Primeiro marco do projeto

O primeiro objetivo concreto não é criar um mundo completo nem uma
inteligência autônoma.

É conseguir executar esta sequência:

1.  Abrir o Ollama.
2.  Iniciar o backend Python.
3.  Abrir o projeto no Godot.
4.  Digitar uma mensagem na interface.
5.  Receber uma resposta do Qwen local.
6.  Fechar tudo e repetir o processo sem conexão com a internet.

Quando isso funcionar, teremos a fundação técnica do projeto.

## Princípios que devem orientar o desenvolvimento

1.  **Offline primeiro:** nenhuma funcionalidade essencial deve depender
    de serviços externos.
2.  **Desenvolvimento incremental:** cada etapa precisa funcionar antes
    da próxima.
3.  **Memória explícita:** não depender apenas do histórico temporário
    do modelo.
4.  **Estado controlado pelo programa:** o Python e o Godot mantêm os
    dados oficiais da simulação.
5.  **Modelo como componente, não como o jogo inteiro:** o LLM
    interpreta, conversa e sugere; o código valida e executa.
6.  **Economia de recursos:** evitar chamadas desnecessárias ao modelo,
    especialmente no notebook de 16 GB.
7.  **Testes frequentes:** medir velocidade, memória e consistência no
    hardware real.

------------------------------------------------------------------------

## Referências técnicas

-   Ollama --- instalação para Linux: https://ollama.com/download/linux
-   Biblioteca de modelos Ollama: https://ollama.com/library
-   Qwen3 no Ollama: https://ollama.com/library/qwen3
-   API do Ollama:
    https://github.com/ollama/ollama/blob/main/docs/api.md
-   Godot Engine: https://godotengine.org/
-   Documentação Godot: https://docs.godotengine.org/
-   FastAPI: https://fastapi.tiangolo.com/
-   SQLite: https://www.sqlite.org/docs.html
