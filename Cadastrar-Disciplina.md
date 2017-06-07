# Cadastrar Disciplina

### DESCRIÇÃO
Efetuar o cadastro de disciplinas no sistema.

### ATORES
1. Secretário

### PRE CONDIÇÕES


### FLUXO PRINCIPAL
1. Usuário acessa o módulo de cadastros.
2. Sistema exibe as seguintes opções: [Cadastrar Alunos](Cadastrar-Aluno),[Cadastrar Responsável Financeiro](Cadastrar-Responsável),[Cadastrar Professor](Cadastrar-Professor),[Cadastrar Disciplinas](Cadastrar-Disciplina),[Cadastrar Turma](Cadastrar-Turma).
3. Usuário acessa o cadastro de Disciplinas.
4. Sistema exibe as Disciplinas já cadastradas.
5. Usuário seleciona opção "Incluir".
6. Sistema exibe a tela de cadastro de disciplinas, com os seguintes campos: NOME, TURNO, CURSO.
7. Usuário preenche os dados solicitados.
8. Sistema cadastra nova turma de acordo com a regra: RN1.
9. Sistema exibe mensagem de sucesso "Disciplina salva com sucesso"

### FLUXOS ALTERNATIVOS
**(Nome da Disciplina duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe disciplina com o mesmo nome".

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. TURNO
3. CURSO

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o nome da disciplina)
- O sistema não deve permitir o cadastro de disciplina com um nome já existente.