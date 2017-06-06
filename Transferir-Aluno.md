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
6. Sistema exibe menu com opções: Cancelar Matrícula, Transferir Aluno, Efetuar envio de Carnê Por E-mail, Imprimir Carnê das Mensalidades.
7. Usuário seleciona a opção "Transferir Aluno".
8. Sistema exibe a seguinte mensagem "Confirmar cancelamento de enturmação e mensalidades vinculadas ?".
9. Usuário confirma a operação no sistema selecionando "OK".
10. Sistema efetua o cancelamento da enturmação anterior do aluno.
11. Sistema efetua o cancelamento das mensalidades vinculadas.
12. Sistema informa a seguinte mensagem "Enturmação e mensalidades canceladas com sucesso!".
13. Sistema exibe a tela de turmas já cadastradas.
14. Usuário seleciona a nova turma.
15. Sistema válida as regras de negócio RN1 e RN2. 
16. Sistema cadastra o Aluno na nova turma; conforme caso de uso [Enturmar Aluno](Enturmar-Aluno).
17. Sistema exibe mensagem de sucesso "Aluno enturmado em nova Turma com sucesso".

### FLUXOS ALTERNATIVOS
 **(Nome da turma duplicado)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Já existe turma com o mesmo nome".
 
**(Curso/Ano/Disciplina duplicado)**
1. Sistema valida regra de negócio RN2.
2. Sistema exibe mensagem "Já existe curso/ano/disciplina cadastrado".

### ESTRUTURA DE DADOS
**TRANSFERIR ALUNO**
1. NOME.
2. TURNO.
3. CURSO.
4. DISCIPLINA.
5. ANO LETIVO.
6. RESPONSÁVEL ACADÊMICO.

 ### REGRAS DE NEGÓCIO
 **(RN1)** (Validar pendências financeiras)
- O sistema não deve permitir a transferência do aluno que conste com mensalidades em atraso.

**(RN2)** (Validar pendências com biblioteca)
- O sistema não deve permitir transferência do aluno que conste com pendências de devolução ou pagamento de débitos da biblioteca.