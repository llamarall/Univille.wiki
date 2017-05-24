### DESCRIÇÃO 
Efetuar o Cadastro dos professores

### ATORES
1. Secretária 

### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Turma ](Cadastrar-Turma)
2. Ter Executado [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro de Professores"
2. Sistema mostra consulta de professores
3. Usuário clica na tecla "Cadastrar"
4. Usuário Abre a tela de cadastro (Conforme protótipo anexo)
5. Usuário Preenche as informações
6. Usuário Clica no botão "Salvar"
7. Sistema valida as regras de negocio
8. Sistema exibe mensagem "Salva com sucesso"

### FLUXOS ALTERNATIVOS
Alternativo ao passo 5
1. Usuario não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Professores)**
1. Nome
2. Endereço
3. Telefone de contato
4. Disciplina
5. Sexo
6. RG
7. E-mail
8. CPF

### REGRAS-DE-NEGOCIO
1. R1 - Valida preenchimento dos campos obrigatórios