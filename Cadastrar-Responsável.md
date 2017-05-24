 ### DESCRIÇÃO 
Efetuar cadastro do responsável no sistema

### ATORES
1. Secretária 


### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-aluno)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro do Responsável"
2. Sistema mostra consulta dos Responsáveis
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
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Responsável)**
1. Nome
2. Aluno pelo qual é responsável
3. Endereço
4. Telefone
5. CPF
### REGRAS-DE-NEGOCIO
1. R1 - Valida preenchimento dos campos obrigatórios