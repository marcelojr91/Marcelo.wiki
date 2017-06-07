# Enturmar Aluno

### DESCRIÇÃO
Efetuar a enturmação do aluno na turma.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Aluno.](Cadastrar-Aluno)
2. [Turma.](Cadastrar-Turma)

### FLUXO PRINCIPAL
1. Usuário acessa o módulo Acadêmico.
2. Sistema exibe as seguintes opções: [Enturmar Aluno](Enturmar-Aluno), [Transferir Aluno](Transferir-Aluno), [Digitar Notas das Avaliações](Digitar-Notas-das-Avaliações), [Digitar Notas dos Trabalhos](Digitar-Notas-dos-Trabalhos), [Consultar Notas](Consultar-Notas), [Consultar Agenda das Avaliações](Consultar-Agenda-das-Avaliações), [Agendar Avaliação](Agendar-Avaliação).
3. Usuário seleciona opção "Enturmar Aluno".
4. Sistema exibe a tela de Alunos cadastrados.
5. Usuário seleciona o Aluno desejado.
6. Sistema cadastra o Aluno na nova turma de acordo com as regras: RN1, RN2.
7. Sistema exibe mensagem de sucesso: "Aluno enturmado com sucesso".
8. Sistema atualiza o total de alunos.
9. Sistema exibe mensagem de aviso: "Você deseja [Gerar as Mensalidades](Gerar-Mensalidade) para o aluno? ".

### FLUXOS ALTERNATIVOS
 **(Aluno já enturmado)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Aluno já está enturmado em uma turma".

**(Limite Máximo de Alunos Ultrapassados)**
1. Sistema valida regra de negócio RN2.
2. Sistema exibe mensagem "Números de alunos ultrapassado, Enturmação Cancelada!".

### ESTRUTURA DE DADOS
**ENTURMAR ALUNO**
1. ALUNO
2. RESPONSÁVEL ACADÊMICO.
3. TURNO.
4. TURMA.
5. DISCIPLINAS.
6. ANO LETIVO.

 ### REGRAS DE NEGÓCIO
 **(RN1)** (Validar enturmação do aluno)
- O sistema deve permitir enturmar o Aluno em uma única turma.

**(RN2)** (Validar número de alunos)
- O sistema não deve permitir enturmar o Aluno em uma turma cuja capacidade de 50 alunos já esteja completa. 
