# OFUSCADOR GENÉRICO DE JS

Este projeto oferece um **ofuscador genérico de JavaScript** capaz de processar pastas, arquivos `.js` individuais ou arquivos `.zip` contendo projetos JavaScript. Ele utiliza as bibliotecas `javascript-obfuscator` e `adm-zip` para realizar a ofuscação e manipulação de arquivos, respectivamente.

## Funcionalidades

O ofuscador suporta três modos principais de operação, determinados pelo conteúdo colocado na pasta de entrada `ofuscar/`:

1.  **Ofuscação de Pasta:** Se a pasta `ofuscar/` contiver uma subpasta com arquivos `.js`, o script varrerá recursivamente essa subpasta, ofuscando todos os arquivos `.js` encontrados e copiando os demais arquivos para a pasta de saída.
2.  **Ofuscação de Arquivo Único:** Se a pasta `ofuscar/` contiver um único arquivo `.js`, este será ofuscado individualmente e o resultado será salvo na pasta de saída.
3.  **Ofuscação de Arquivo ZIP:** Se a pasta `ofuscar/` contiver um arquivo `.zip`, o script extrairá o conteúdo do `.zip` para uma pasta temporária, ofuscará os arquivos `.js` dentro dela e, em seguida, copiará a estrutura ofuscada para a pasta de saída, removendo a pasta temporária ao final.

O resultado da ofuscação é sempre gerado na pasta `resultado/`.

## Uso

Para utilizar o ofuscador, siga os passos abaixo:

1.  **Instale as dependências:**
    ```bash
    npm install javascript-obfuscator adm-zip
    ```

2.  **Prepare os arquivos de entrada:**
    Crie uma pasta chamada `ofuscar/` (se ainda não existir) no mesmo diretório do script `ofuscar.js`.
    Dentro da pasta `ofuscar/`, coloque um dos seguintes:
    *   Uma **pasta** contendo seus arquivos `.js`.
    *   Um **arquivo `.js`** solto.
    *   Um **arquivo `.zip`** contendo seu projeto JavaScript.

3.  **Execute o script:**
    ```bash
    node ofuscar.js
    ```

4.  **Verifique o resultado:**
    Os arquivos ofuscados serão gerados na pasta `resultado/`.

## Estrutura do Projeto

```
. 
├── node_modules/           # Dependências do projeto
├── ofuscar/                # Pasta de entrada para os arquivos a serem ofuscados
│   └── seu_projeto/        # Exemplo: uma pasta com seus arquivos JS
│       ├── arquivo1.js
│       └── subpasta/arquivo2.js
├── ofuscar.js              # O script principal do ofuscador
├── package-lock.json       # Bloqueio de dependências
├── package.json            # Definições do projeto e dependências
└── resultado/              # Pasta de saída para os arquivos ofuscados
    └── seu_projeto/        # Exemplo: a estrutura ofuscada do seu projeto
        ├── arquivo1.js
        └── subpasta/arquivo2.js
```

## Configurações de Ofuscação

O script `ofuscar.js` utiliza um conjunto de configurações robustas para a ofuscação, visando maximizar a proteção do código. As principais opções configuradas são:

*   `compact: true`
*   `controlFlowFlattening: true`
*   `controlFlowFlatteningThreshold: 0.75`
*   `deadCodeInjection: true`
*   `deadCodeInjectionThreshold: 0.4`
*   `debugProtection: false`
*   `debugProtectionInterval: 0`
*   `disableConsoleOutput: false`
*   `identifierNamesGenerator: 'hexadecimal'`
*   `log: false`
*   `numbersToExpressions: true`
*   `renameGlobals: false`
*   `rotateStringArray: true`
*   `selfDefending: false`
*   `shuffleStringArray: true`
*   `simplify: true`
*   `splitStrings: true`
*   `stringArray: true`
*   `stringArrayCallsTransform: true`
*   `stringArrayCallsTransformThreshold: 0.75`
*   `stringArrayEncoding: ['base64']`
*   `stringArrayIndexShift: true`
*   `stringArrayThreshold: 0.75`
*   `target: 'node'`
*   `transformObjectKeys: true`
*   `unicodeEscapeSequence: true`

## Padrões Ignorados

O ofuscador ignora automaticamente as seguintes pastas e arquivos durante a varredura:

*   `node_modules`
*   `.git`
*   `dist`
*   `build`

## Fluxo de Funcionamento Detalhado

O script `ofuscar.js` segue o seguinte fluxo lógico:

1.  **Inicialização:** Exibe um cabeçalho informativo.
2.  **Verificação da Pasta de Entrada (`ofuscar/`):**
    *   Se a pasta `ofuscar/` não existir, ela é criada e o script é encerrado com uma mensagem de aviso para o usuário colocar os arquivos.
    *   Se a pasta `ofuscar/` estiver vazia, o script é encerrado com uma mensagem de erro, instruindo o usuário a adicionar conteúdo.
3.  **Determinação do Modo de Operação:**
    *   **Múltiplos Itens (não ZIP único):** Se houver mais de um item na pasta `ofuscar/` (e não for um único arquivo `.zip`), o script assume o **Modo Pasta** e processa a `INPUT_DIR` diretamente.
    *   **Item Único:** Se houver apenas um item, o script verifica se é um diretório, um arquivo `.zip` ou um arquivo `.js`.
        *   **Diretório:** Entra no **Modo Pasta** e processa o diretório encontrado.
        *   **Arquivo `.zip`:** Entra no **Modo ZIP** e processa o arquivo `.zip`.
        *   **Arquivo `.js`:** Entra no **Modo Arquivo Único** e processa o arquivo `.js`.
4.  **Processamento:** Dependendo do modo, o script realiza as seguintes ações:
    *   **Modo Pasta:** Varre recursivamente a pasta de entrada, ofusca arquivos `.js` e copia outros arquivos para a pasta de saída, mantendo a estrutura de diretórios.
    *   **Modo Arquivo Único:** Lê o arquivo `.js`, ofusca seu conteúdo e salva o resultado na pasta de saída.
    *   **Modo ZIP:** Extrai o `.zip` para uma pasta temporária, varre, ofusca e copia os arquivos para a pasta de saída, e então remove a pasta temporária.
5.  **Relatório:** Ao final, exibe um resumo da operação, informando o número de arquivos ofuscados com sucesso e com erros, e o caminho da pasta de saída.

## Referências

*   [Conteúdo original do `ofuscar.js`](https://hastebin.com/share/xakuqukuyo.javascript)
*   [javascript-obfuscator](https://www.npmjs.com/package/javascript-obfuscator)
*   [adm-zip](https://www.npmjs.com/package/adm-zip)
