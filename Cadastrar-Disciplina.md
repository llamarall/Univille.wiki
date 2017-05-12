 ### DESCRIÇÃO 
Efetuar cadastro de disciplinas no sistema

### ATORES
1. Secretária 


### PRÉ-CONDIÇÕES
1. [Cadastrar Professor](Cadastrar-professor)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro de Disciplina"
2. Sistema mostra consulta de disciplinas
3. Usuário clica na tecla "Cadastrar"
4. Usuário Abre a tela de cadastro (Conforme protótipo anexo)
5. Usuário Preenche as informações
6. Usuário Clica no botão "Salvar"
7. Sistema valida as regras de negocio
8. Sistema exibe mensagem "Salva com sucesso"

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5.
1. Usuário não preencheu nome da disciplina
2. Valida RN1
3. Mensagem "Campo Incorreto"

### ESTRUTURA DE DADOS
**(Disciplina)**
1. Nome
2. Professor

### REGRAS-DE-NEGOCIO
1. R1 - Valida campos do cadastro(Tamanho, não duplicado)
