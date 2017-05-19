# Cadastrar Professor

### DESCRIÇÃO
Efetuar o cadastro dos Professores no sistema.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Disciplinas](Cadastrar-Disciplina).

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de Professores.
2. Sistema exibe os professores já cadastrados.
3. Usuário seleciona opção "Incluir".
4. Sistema exibe a tela de cadastro de Professores, com os seguintes campos: NOME,ÁREA DE FORMAÇÃO, IDADE, CPF, ENDEREÇO, SEXO.
5. Usuário preenche os dados solicitados.
6. Sistema cadastra novo Professor de acordo com a regra: RN1.
7. Sistema exibe mensagem de sucesso "Professor salvo com sucesso".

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
