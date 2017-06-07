# Cadastrar Professor

### DESCRIÇÃO
Efetuar o cadastro dos Professores no sistema.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Disciplinas](Cadastrar-Disciplina).

### FLUXO PRINCIPAL
1. Usuário acessa o módulo de cadastros.
2. Sistema exibe as seguintes opções: [Cadastrar Alunos](Cadastrar-Aluno),[Cadastrar Responsável Financeiro](Cadastrar-Responsável),[Cadastrar Professor](Cadastrar-Professor),[Cadastrar Disciplinas](Cadastrar-Disciplina),[Cadastrar Turma](Cadastrar-Turma).
3. Usuário acessa o cadastro de Professores.
4. Sistema exibe os professores já cadastrados.
5. Usuário seleciona opção "Incluir".
6. Sistema exibe a tela de cadastro de Professores, com os seguintes campos: NOME,ÁREA DE FORMAÇÃO, IDADE, CPF, ENDEREÇO, SEXO.
7. Usuário preenche os dados solicitados.
8. Sistema cadastra novo Professor de acordo com a regra: RN1.
9. Sistema exibe mensagem de sucesso "Professor salvo com sucesso".

### FLUXOS ALTERNATIVOS
**(Nome e CPF de Professor duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe Professor com o mesmo Nome e CPF".


### ESTRUTURA DE DADOS
**PROFESSOR**
1. NOME.
2. ÁREA DE FORMAÇÃO.
3. IDADE.
4. CPF.
5. ENDEREÇO.
6. SEXO.

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o Nome e CPF do Professor).
- O sistema não deve permitir o cadastro de Professor com um Nome e CPF já existente.
