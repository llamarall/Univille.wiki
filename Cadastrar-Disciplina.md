 ### DESCRIÇÃO 
Efetuar cadastro de disciplinas no sistema

### ATORES
1. Secretária 


### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Curso](Cadastrar-Curso)
2. Ter Executado [Cadastrar Professores](Cadastrar-Professores)
3. Ter Executado [Cadastrar Turma](Cadastrar-Turma)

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
Alternativa ao passo 7.
1. Usuário não preencheu nome da disciplina
2. Valida RN1
3. Mensagem "Deve ter 5 caracteres"

### ESTRUTURA DE DADOS
**(Disciplina)**
1. Nome
2. Ano
3. Sala
4. [Turma](Cadastrar-turma)
5. [Curso](Cadastrar-curso)

### REGRAS-DE-NEGOCIO
1. R1 - Valida Nome da turma (Tamanho, Não duplicado)
