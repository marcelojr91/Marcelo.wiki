# Transferir Aluno

### DESCRIÇÃO
Efetuar a transferência do aluno para outra turma.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Aluno.](Cadastrar-Aluno)
2. [Turma.](Cadastrar-Turma)


### FLUXO PRINCIPAL
1. Usuário acessa o módulo Acadêmico.
2. Sistema exibe as seguintes opções: [Enturmar Aluno](Enturmar-Aluno),[Transferir Aluno](Transferir-Aluno),[Digitar Notas das Avaliações](Digitar-Notas-das-Avaliações),[Digitar Notas dos Trabalhos](Digitar-Notas-dos-Trabalhos),[Consultar Notas](Consultar-Notas),[Consultar Agenda das Avaliações](Consultar-Agenda-das-Avaliações),[Agendar Avaliação](Agendar-Avaliação).
3. Usuário seleciona a opção Transferir Aluno.
4. Sistema exibe Alunos já enturmados.
5. Usuário seleciona o Aluno desejado.
6. Sistema exibe a seguinte mensagem "Confirmar [Cancelamento das mensalidades](Cancelar-Mensalidade) e da enturmação ?".
7. Usuário confirma a operação selecionando "OK".
8. Sistema efetua o cancelamento da enturmação anterior do aluno conforme RN1.
9. Sistema efetua o cancelamento das mensalidades vinculadas conforme caso de uso [Cancelar Mensalidades](Cancelar-Mensalidade).
10. Sistema informa a seguinte mensagem "Enturmação e mensalidades canceladas com sucesso!".
11. Sistema exibe a tela de turmas já cadastradas.
12. Usuário seleciona a nova turma. 
13. Sistema cadastra o Aluno na nova turma; conforme caso de uso [Enturmar Aluno](Enturmar-Aluno).
14. Sistema exibe mensagem de sucesso "Aluno enturmado em nova Turma com sucesso".

### FLUXOS ALTERNATIVOS
 **(Pendência Financeira)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Responsável Acadêmico possui pendências financeiras, deseja [Negociar as Mensalidades em Atraso ](Negociar-Mensalidades-em-Atraso) ?"
 
**(Pendência com Biblioteca)**
1. Sistema valida regra de negócio RN2.
2. Sistema exibe mensagem "Aluno possui pendências com a Biblioteca".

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