# Cadastrar Turma

### DESCRIÇÃO
Efetuar o cadastro de turmas no sistema

### ATORES
1. Secretário

### PRE CONDIÇÕES
1. [Professor](Cadastrar-Professor).
2. [Disciplina](Cadastrar-Disciplina).

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de turmas.
2. Sistema exibe as turmas já cadastradas.
3. Usuário seleciona opção "Incluir"
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, DISCIPLINA.
5. Usuário preenche os dados solicitados.
6. Sistema cadastra nova turma de acordo com a regra: RN1.
7 Sistema exibe mensagem de sucesso "Turma salva com sucesso".

### FLUXOS ALTERNATIVOS
**(Nome da turma duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe turma com o mesmo nome".

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. TURNO
3. CURSO
4. DISCIPLINA
5. ANO LETIVO

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o nome da turma)
- O sistema não deve permitir o cadastro de turma com um nome já existente.