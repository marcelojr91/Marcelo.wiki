# Cadastrar Responsável

### DESCRIÇÃO
Efetuar o cadastro do Responsável Financeiro do acadêmico.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Aluno](Cadastrar-Aluno).

### FLUXO PRINCIPAL
1. Usuário acessa o módulo de cadastros.
2. Sistema exibe as seguintes opções: [Cadastrar Alunos](Cadastrar-Aluno),[Cadastrar Responsável Financeiro](Cadastrar-Responsável),[Cadastrar Professor](Cadastrar-Professor),[Cadastrar Disciplinas](Cadastrar-Disciplina),[Cadastrar Turma](Cadastrar-Turma).
3. Usuário acessa o cadastro de Responsável Financeiro.
4. Sistema exibe os alunos já cadastrados no sistema.
5. Usuário pesquisa o Aluno que deseja incluir o Responsável Financeiro.
6. Sistema exibe a tela de cadastro do aluno.
7. Usuário seleciona opção "Incluir Responsável do Acadêmico".
8. Sistema exibe a tela de cadastro de Responsável Acadêmico, com os seguintes campos: NOME, IDADE, CPF, ENDEREÇO, SEXO, PROFISSÃO, ESTADO CIVIL, DADOS BANCÁRIOS.
9. Usuário preenche os dados solicitados.
10. Sistema cadastra o Responsável do Acadêmico de acordo com a regra: RN1.
11. Sistema exibe mensagem de sucesso "Responsável Acadêmico salvo com sucesso".

### FLUXOS ALTERNATIVOS
**(Nome e CPF de Responsável Acadêmico duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe Responsável Acadêmico com o mesmo Nome e CPF".


### ESTRUTURA DE DADOS
**(RESPONSÁVEL ACADÊMICO)**
1. NOME.
2. IDADE.
3. CPF.
4. ENDEREÇO.
5. SEXO.
6. PROFISSÃO.
7. ESTADO CIVIL.
8. DADOS BANCÁRIOS.
9. E-MAIL.

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o Nome e CPF do Responsável Acadêmico).
- O sistema não deve permitir o cadastro de Responsável Acadêmico com um Nome e CPF já existente.
