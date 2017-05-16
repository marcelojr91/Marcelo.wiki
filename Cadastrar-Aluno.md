# TITULO

### NOME 
Cadastrar Aluno

### DESCRIÇÃO
Efetuar o cadastro de alunos no sistema

### ATORES
1. Secretário

## PRE CONDIÇÕES
1. [Curso](Cadastrar-curso).
2. [Disciplina](cadastrar-curso).
3. [Turma](Cadastrar-turma).

### FLUXO PRINCIPAL
1. Usuario acessa o cadastro de alunos.
2. Sistema exibe os alunos já cadastrados.
3. Usuário seleciona opção "Incluir".
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, DISCIPLINA.
5. Usuário preenche os dados solicitados.
6. Sistema cadastra nova turma de acordo com as regras: RN1, RN2.
7 Sistema exibe mensagem de sucesso "Aluno salvo com sucesso".

### FLUXOS ALTERNATIVOS
**(Nome/CPF de aluno duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe aluno com o mesmo nome/CPF".

**(Curso/Ano/Disciplina duplicado)**
1. Sistema valida regra de negócio RN2.
2. Sistema exibe mensagem "Já existe curso/ano/disciplina cadastrado".

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. TURNO
3. CURSO
4. DISCIPLINA
5. ANO LETIVO

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o nome/CPF do Aluno).
- O sistema não deve permitir o cadastro de Aluno com um nome/CPF já existente.
**(RN2)** (Validar a duplicidade de curso/ano/disciplina).
- O sistema deve permitir cadastro de uma unica turma por ano para disciplina e curso.
