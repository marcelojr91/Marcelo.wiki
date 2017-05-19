# Enturmar Aluno

### DESCRIÇÃO
Efetuar a enturmação do aluno na turma.

### ATORES
1. Secretário.

## PRE CONDIÇÕES
1. [Aluno.](Cadastrar-Aluno)
2. [Turma.](Cadastrar-Turma)
3. [Disciplinas.](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de turmas.
2. Sistema exibe as turmas já cadastradas.
3. Usuário seleciona opção "Enturmar Aluno".
4. Sistema exibe a tela de cadastro de Alunos.
5. Usuário seleciona o Aluno desejado.
6. Sistema cadastra o Aluno na nova turma de acordo com a regra: RN1.
7. Sistema exibe mensagem de sucesso "Aluno enturmado com sucesso".

### FLUXOS ALTERNATIVOS
 **(Aluno já enturmado)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Aluno já está enturmado em uma turma".


### ESTRUTURA DE DADOS
**ENTURMAR ALUNO**
1. ALUNO
2. RESPONSAVEL ACADEMICO.
3. TURNO.
4. CURSO.
5. DISCIPLINAS.
6. ANO LETIVO.

 ### REGRAS DE NEGÓCIO
 **(RN1)** (Validar enturmação do aluno)
- O sistema deve permitir enturmar o Aluno em uma unica turma por ano para disciplina e curso.
