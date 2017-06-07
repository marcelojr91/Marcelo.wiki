# Cadastrar Turma

### DESCRIÇÃO
Efetuar o cadastro de turmas no sistema

### ATORES
1. Secretário

### PRE CONDIÇÕES
1. [Professor](Cadastrar-Professor).
2. [Disciplina](Cadastrar-Disciplina).

### FLUXO PRINCIPAL
1. Usuário acessa o módulo de cadastros.
2. Sistema exibe as seguintes opções: [Cadastrar Alunos](Cadastrar-Aluno),[Cadastrar Responsável Financeiro](Cadastrar-Responsável),[Cadastrar Professor](Cadastrar-Professor),[Cadastrar Disciplinas](Cadastrar-Disciplina),[Cadastrar Turma](Cadastrar-Turma).
3. Usuário acessa o cadastro de turmas.
4. Sistema exibe as turmas já cadastradas.
5. Usuário seleciona opção "Incluir"
6. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, DISCIPLINA.
7. Usuário preenche os dados solicitados.
8. Sistema cadastra nova turma de acordo com as regras: RN1, RN2.
9. Sistema exibe mensagem de sucesso "Turma salva com sucesso".

### FLUXOS ALTERNATIVOS
 **(Nome da turma duplicado)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Já existe turma com o mesmo nome".
 
-**(Curso/Ano/Disciplina duplicado)**
-1. Sistema valida regra de negócio RN2.
-2. Sistema exibe mensagem "Já existe curso/ano/disciplina cadastrado".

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

**(RN2)** (Validar a duplicidade de curso/ano/disciplina)
- O sistema deve permitir cadastro de uma unica turma por ano para disciplina e curso.
- O sistema não deve permitir o cadastro de turma com um nome já existente.

