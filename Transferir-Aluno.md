# Transferir Aluno

### DESCRIÇÃO
Efetuar a transferência do aluno para outra turma.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Aluno.](Cadastrar-Aluno)
2. [Turma.](Cadastrar-Turma)


### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de turmas.
2. Sistema exibe as turmas já cadastradas.
3. Usuário seleciona turma em que Aluno está enturmado.
4. Sistema exibe alunos enturmados.
5. Usuário seleciona o Aluno desejado.
6. Sistema exibe menu com opções: Cancelar Matrícula, Transferir Aluno, Efetuar envio de Carnê Por E-mail, Imprimir Mensalidades.
7. Usuário seleciona a opção "Transferir Aluno".
8. Sistema exibe a seguinte mensagem "Confirmar cancelamento de enturmação e mensalidades vinculadas ?".
9. Usuário confirma a operação no sistema selecionando "OK".
8. Sistema efetua o cancelamento da enturmação anterior do aluno.
9. Sistema efetua o cancelamento das mensalidades vinculadas.
10. Sistema informa a seguinte mensagem "Enturmação e mensalidades canceladas com sucesso!".
8. Sistema exibe a tela de turmas já cadastradas.
9. Usuário seleciona a nova turma.
10. Sistema cadastra o Aluno na nova turma; conforme caso de uso [Enturmar Aluno](Enturmar-Aluno).
11. Sistema exibe mensagem de sucesso "Aluno enturmado em nova Turma com sucesso".

### FLUXOS ALTERNATIVOS
 **(Nome da turma duplicado)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Já existe turma com o mesmo nome".
 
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
 **(RN1)** (Validar o nome da turma)
- O sistema não deve permitir o cadastro de turma com um nome já existente.

**(RN2)** (Validar a duplicidade de curso/ano/disciplina)
- O sistema deve permitir cadastro de uma unica turma por ano para disciplina e curso.
- O sistema não deve permitir o cadastro de turma com um nome já existente.