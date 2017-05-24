 ### DESCRIÇÃO 
Efetuar cadastro da Turma no sistema

### ATORES
1. Secretária 


### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-aluno)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro de Turma"
2. Sistema mostra consulta de Turma
3. Usuário clica na tecla "Cadastrar"
4. Usuário Abre a tela de cadastro (Conforme protótipo anexo)
5. Usuário Preenche as informações
6. Usuário Clica no botão "Salvar"
7. Sistema valida as regras de negocio
8. Sistema exibe mensagem "Salva com sucesso"

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Campo Obrigatório não preenchido"

### ESTRUTURA DE DADOS
**(Turma)**
1. Ano
2. Nome

### REGRAS-DE-NEGOCIO
1. RN1 - Valida campos obrigatórios 
