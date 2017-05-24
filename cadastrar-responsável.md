 ### DESCRIÇÃO 
Efetuar cadastro do responsável no sistema

### ATORES
1. Secretaria 


### PRÉ-CONDIÇÕES
Cadastrar Aluno (cadastrar-aluno)
### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro do Aluno"
2. Sistema mostra consulta do aluno
3. Usuário clica na tecla "Cadastrar"
4. Usuário Abre a tela de cadastro (Conforme protótipo anexo)
5. Usuário Preenche as informações
6. Usuário Clica no botão "Salvar"
7. Sistema valida as regras de negocio
8. Sistema exibe mensagem "Cadastro Completo"

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Disciplina)**
1. Nome
2. Sexo
3. Idade
4. RG
5. Endereço
6. Nome do responsável
7. Telefone de contato
8. E-mail

### REGRAS-DE-NEGOCIO
1. R1 - Valida campos obrigatórios(Tamanho, não duplicado)
