### JS-Lib: Validador de Links Markdown
Este projeto foi desenvolvido durante o curso de "JavaScript com Node.js: criando sua primeira biblioteca" na Alura. O objetivo principal é criar uma ferramenta de linha de comando (CLI) capaz de ler arquivos localmente, extrair links no formato Markdown e verificar o status desses links.

🔨 Funcionalidades do projeto
Leitura de Arquivos: Utiliza a biblioteca nativa fs do Node.js para acessar diretórios e arquivos.

Extração de Links: Implementação de Expressões Regulares (Regex) para identificar padrões de links Markdown.

CLI (Interface de Linha de Comando): Interação direta via terminal passando o caminho do arquivo como argumento.

Validação de HTTP (Opcional/Avançado): Verificação do status de resposta dos links encontrados (200 OK, 404 Not Found, etc).

🚀 Tecnologias utilizadas
Node.js (v18+)

Chalk (Para estilizar as mensagens no terminal)

Expressões Regulares (Regex)

Promessas (Async/Await)

📦 Como instalar e rodar o projeto
Clone o repositório:

# 1
git clone https://github.com/AbimaelSantos8/primeira-biblioteca.git
Entre na pasta do projeto:

# 2
cd nome-do-repositorio
Instale as dependências:

# 3
npm install
Execute a biblioteca via terminal:
Para ler um arquivo específico:

# 4
node index.js ./arquivos/texto.md
Para validar os links (caso tenha implementado a validação):


node index.js ./arquivos/texto.md --validar