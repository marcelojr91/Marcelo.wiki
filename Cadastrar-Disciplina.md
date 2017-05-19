# Cadastrar Disciplina

### DESCRIÇÃO
Efetuar o cadastro de disciplinas no sistema.

### ATORES
1. Secretário

### PRE CONDIÇÕES


### FLUXO PRINCIPAL
1. Usuario acessa o cadastro de Disciplinas.
2. Sistema exibe as Disciplinas já cadastradas.
3. Usuário seleciona opção "Incluir".
4. Sistema exibe a tela de cadastro de disciplinas, com os seguintes campos: NOME, TURNO, CURSO.
5. Usuário preenche os dados solicitados.
6. Sistema cadastra nova turma de acordo com as regras: RN1, RN2.
7 Sistema exibe mensagem de sucesso "Disciplina salva com sucesso"

### FLUXOS ALTERNATIVOS
**(Nome da Disciplina duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe disciplina com o mesmo nome".

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. TURNO
3. CURSO

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o nome da disciplina)
- O sistema não deve permitir o cadastro de disciplina com um nome já existente.