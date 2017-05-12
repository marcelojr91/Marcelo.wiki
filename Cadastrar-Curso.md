# TITULO

### NOME 
Cadastrar Curso

### DESCRIÇÃO
Efetuar o cadastro de cursos no sistema.

### ATORES
1. Secretário

## PRE CONDIÇÕES
1. [Cadastro de Disciplina](Cadastrar-Disciplina).
2. [Cadastro de Curso](Cadastrar-Curso).

### FLUXO PRINCIPAL
1. Usuario acessa o cadastro de cursos.
2. Sistema exibe os cursos já cadastrados.
3. Usuário seleciona opção "Incluir"
4. Sistema exibe a tela de cadastro de cursos, com os seguintes campos: NOME, TURNO, DISCIPLINAS.
5. Usuário preenche os dados solicitados.
6. Sistema cadastra nova turma de acordo com as regras: RN1, RN2.
7 Sistema exibe mensagem de sucesso "Curso salvo com sucesso"

### FLUXOS ALTERNATIVOS
**(Nome da turma duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe curso com o mesmo nome".

**(Ano/Disciplina duplicado)**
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
**(RN1)** (Validar o nome da)
- O sistema não deve permitir o cadastro de turma com um nome já existente.
**(RN2)** (Validar a duplicidade de curso/ano/disciplina)
- O sistema deve permitir cadastro de uma unica turma por ano para disciplina e curso.
