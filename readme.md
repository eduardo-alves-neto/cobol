# COBOL = COmmon Business-Oriented Language

## 📖 História e Características

COBOL foi criada nos anos 60 (especificamente em 1959) para processamento de dados comerciais e administrativos. É uma linguagem:

- **Focada em negócios**: Criada especificamente para processar dados estruturados (arquivos, relatórios e registros)
- **Legível**: Sintaxe próxima ao inglês, facilitando a leitura por pessoas não-técnicas
- **Robusta**: Amplamente utilizada em sistemas bancários, governamentais e grandes corporações
- **Duradoura**: Ainda hoje processa trilhões de transações diariamente no mundo

## 🏗️ Estrutura de um Programa COBOL

Todo programa COBOL é dividido em 4 divisões obrigatórias:

### 1. IDENTIFICATION DIVISION - "QUEM SOU EU?"
- Identifica o programa
- Contém metadados como nome, autor, data de criação
```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. HELLO-WORLD.
AUTHOR. SEU-NOME.
DATE-WRITTEN. 29/08/2025.
```

### 2. ENVIRONMENT DIVISION - "ONDE VOU RODAR?"
- Especifica o ambiente de execução
- Define configurações de hardware e software
- Mapeia arquivos físicos para nomes lógicos
```cobol
ENVIRONMENT DIVISION.
CONFIGURATION SECTION.
SOURCE-COMPUTER. IBM-PC.
OBJECT-COMPUTER. IBM-PC.
```

### 3. DATA DIVISION - "QUE DADOS USO?"
- Define todas as variáveis e estruturas de dados
- Descreve layout de arquivos e registros
- Especifica áreas de trabalho na memória
```cobol
DATA DIVISION.
WORKING-STORAGE SECTION.
01 WS-CONTADOR     PIC 9(3) VALUE 0.
01 WS-NOME         PIC X(30).
```

### 4. PROCEDURE DIVISION - "O QUE FAÇO?"
- Contém a lógica do programa
- Onde ficam os comandos executáveis
- Estruturada em parágrafos e seções
```cobol
PROCEDURE DIVISION.
MAIN-PARA.
    DISPLAY 'Hello World'.
    STOP RUN.
```

## 📏 Sistema de Colunas do COBOL

COBOL usa um sistema rígido de colunas (herança dos cartões perfurados):

| Colunas | Uso | Descrição |
|---------|-----|-----------|
| 1-6 | **Área de Sequência** | Numeração sequencial (000100, 000200, etc.) |
| 7 | **Área de Indicador** | Marca comentários (*), continuação (-) ou debug (D) |
| 8-11 | **Área A** | Divisões, seções, parágrafos, números de nível 01-49 |
| 12-72 | **Área B** | Comandos, instruções, números de nível 05-49 |
| 73-80 | **Área de Identificação** | Identificação do programa (ignorada pelo compilador) |

### Exemplo de Formatação:
```
000100 IDENTIFICATION DIVISION.
000200 PROGRAM-ID. EXEMPLO.
000300 PROCEDURE DIVISION.
000400 INICIO.
000500     DISPLAY 'Olá Mundo'.
000600     STOP RUN.
```

## 🔢 Tipos de Dados Principais

### PIC (Picture) Clauses
- **PIC 9(n)**: Numérico com n dígitos
  - `PIC 9(5)` = 12345
- **PIC X(n)**: Alfanumérico com n caracteres
  - `PIC X(10)` = 'JOÃO SILVA'
- **PIC A(n)**: Apenas letras com n caracteres
- **PIC 9(n)V9(m)**: Decimal com n dígitos inteiros e m decimais
  - `PIC 9(3)V9(2)` = 123.45

### Níveis de Dados
- **01-49**: Estruturas de dados
- **66**: Renaming (RENAMES)
- **77**: Variáveis independentes
- **88**: Condition names (valores de condição)

## 🎯 Comandos Básicos

| Comando | Função | Exemplo |
|---------|--------|---------|
| `DISPLAY` | Exibir na tela | `DISPLAY 'Hello World'` |
| `ACCEPT` | Ler entrada | `ACCEPT WS-NOME` |
| `MOVE` | Mover/copiar dados | `MOVE 100 TO WS-CONTADOR` |
| `ADD` | Somar | `ADD 1 TO WS-CONTADOR` |
| `SUBTRACT` | Subtrair | `SUBTRACT 5 FROM WS-TOTAL` |
| `MULTIPLY` | Multiplicar | `MULTIPLY WS-QTD BY WS-PRECO` |
| `DIVIDE` | Dividir | `DIVIDE WS-TOTAL BY 10` |
| `IF/ELSE/END-IF` | Condicionais | `IF WS-IDADE > 18 THEN...` |
| `PERFORM` | Executar parágrafo | `PERFORM CALCULA-TOTAL` |
| `STOP RUN` | Terminar programa | `STOP RUN` |

## 🔄 Estruturas de Controle

### Condicionais
```cobol
IF WS-IDADE >= 18
    DISPLAY 'Maior de idade'
ELSE
    DISPLAY 'Menor de idade'
END-IF.
```

### Loops
```cobol
PERFORM VARYING WS-I FROM 1 BY 1 UNTIL WS-I > 10
    DISPLAY 'Número: ' WS-I
END-PERFORM.
```

## 🗂️ Trabalhando com Arquivos

```cobol
ENVIRONMENT DIVISION.
INPUT-OUTPUT SECTION.
FILE-CONTROL.
    SELECT ARQUIVO-CLIENTES ASSIGN TO 'clientes.dat'
    ORGANIZATION IS LINE SEQUENTIAL.

DATA DIVISION.
FILE SECTION.
FD ARQUIVO-CLIENTES.
01 REGISTRO-CLIENTE.
   05 CLIENTE-ID     PIC 9(5).
   05 CLIENTE-NOME   PIC X(30).
   05 CLIENTE-IDADE  PIC 9(3).

PROCEDURE DIVISION.
    OPEN INPUT ARQUIVO-CLIENTES.
    READ ARQUIVO-CLIENTES.
    CLOSE ARQUIVO-CLIENTES.
```

## 🛠️ Instalação do GnuCOBOL no Windows

acesse: https://youtu.be/77DFz63qIl0?si=snFzdOLYUpm6UlXN


## 🚀 Compilação e Execução

### Passo a Passo Completo no Windows:

#### 1. Criar um Programa COBOL
Crie um arquivo `hello.cob`:
```cobol
000100 IDENTIFICATION DIVISION.
000200 PROGRAM-ID. HELLO-WORLD.
000300 PROCEDURE DIVISION.
000400     DISPLAY 'Olá Mundo COBOL!'.
000500     STOP RUN.
```

#### 2. Compilar o Programa
```bash
# Abra PowerShell no diretório do arquivo
# Compilar gerando executável:
cobc -x -o hello.exe hello.cob

# Ou compilar sem especificar nome (gera hello.exe automaticamente):
cobc -x hello.cob
```

#### 3. Executar o Programa
```bash
# No PowerShell:
.\hello.exe

# Ou no CMD:
hello.exe
```

### Opções de Compilação Úteis:

| Opção | Descrição | Exemplo |
|-------|-----------|---------|
| `-x` | Gera executável | `cobc -x programa.cob` |
| `-o nome` | Define nome do executável | `cobc -x -o meuapp.exe programa.cob` |
| `-free` | Formato livre (sem colunas rígidas) | `cobc -x -free programa.cob` |
| `-debug` | Inclui informações de debug | `cobc -x -debug programa.cob` |
| `-Wall` | Mostra todos os avisos | `cobc -x -Wall programa.cob` |
| `-std=default` | Usa padrão COBOL | `cobc -x -std=default programa.cob` |

### Exemplo Completo de Compilação:
```bash
# Compilar com todas as opções recomendadas:
cobc -x -Wall -debug -o meuapp.exe programa.cob

# Executar:
.\meuapp.exe
```

### 🚨 Solução de Problemas Comuns:

1. **"cobc não é reconhecido"**:
   - Verifique se GnuCOBOL está no PATH
   - Reinicie o terminal após a instalação

2. **Erro ao executar .exe**:
   - Use `.\programa.exe` no PowerShell
   - Ou execute diretamente no CMD

3. **Erro de compilação**:
   - Verifique a formatação das colunas (use `-free` se necessário)
   - Certifique-se que pontos estão nos lugares corretos

### Compiladores Populares:
- **GnuCOBOL** (gratuito, open source) ✅ **Recomendado para iniciantes**
- **Micro Focus COBOL** (comercial)
- **IBM COBOL** (mainframe)

## 💡 Dicas Importantes

1. **Case Insensitive**: COBOL não diferencia maiúsculas de minúsculas
2. **Pontos são obrigatórios**: Toda divisão/seção termina com ponto
3. **Indentação**: Use espaços para melhorar legibilidade
4. **Comentários**: Use `*` na coluna 7 para comentários
5. **Continuação**: Use `-` na coluna 7 para continuar linha anterior

## 📚 Recursos para Aprender

- [GnuCOBOL Documentation](https://gnucobol.sourceforge.io/)
- [COBOL Programming Course](https://www.tutorialspoint.com/cobol/)
- [IBM COBOL Guide](https://www.ibm.com/docs/en/cobol-zos)

---

> 💼 **Curiosidade**: Estima-se que 95% das transações ATM e 80% das transações de cartão de crédito ainda passam por sistemas COBOL!
