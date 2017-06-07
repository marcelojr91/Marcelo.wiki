# Cadastrar Aluno

### DESCRIÇÃO
Efetuar o cadastro de alunos no sistema.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Turma](Cadastrar-turma).

### FLUXO PRINCIPAL
1. Usuário acessa o módulo de cadastros.
2. Sistema exibe as seguintes opções: [Cadastrar Alunos](Cadastrar-Aluno),[Cadastrar Responsável Financeiro](Cadastrar-Responsável),[Cadastrar Professor](Cadastrar-Professor),[Cadastrar Disciplinas](Cadastrar-Disciplina),[Cadastrar Turma](Cadastrar-Turma).
1. Usuário acessa o cadastro de alunos.
2. Sistema exibe os alunos já cadastrados.
3. Usuário seleciona opção "Incluir".
4. Sistema exibe a tela de cadastro de alunos, com os seguintes campos: NOME, IDADE, CPF, ENDEREÇO, SEXO.
5. Usuário preenche os dados solicitados.
6. Sistema cadastra novo aluno de acordo com a regra: RN1.
7. Sistema exibe mensagem de sucesso "Aluno salvo com sucesso".

### FLUXOS ALTERNATIVOS
**(Nome e CPF de aluno duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe aluno com o mesmo Nome e CPF".


### ESTRUTURA DE DADOS
**ALUNO**
1. NOME.
2. IDADE.
3. CPF.
4. ENDEREÇO.
5. SEXO.
6. MATRICULA.
7. E-MAIL.

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o Nome e CPF do Aluno).
- O sistema não deve permitir o cadastro de Aluno com um Nome e CPF já existente.
