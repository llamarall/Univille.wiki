### DESCRIÇÃO 
Consultar a notas das avaliações/trabalhos

### ATORES
1. Secretaria
2. Professor
3. Coordenador
4. Aluno
5. Responsável 

### PRÉ-CONDIÇÕES
1. [Cadastro de Aluno](cadastro-aluno)
2. [Cadastro de Turma](cadastro-turma)
3. [Cadastro de Disciplina](cadastro-disciplina)
4. [Digitar nota das avaliações](digitar-notas-das-avaliações)
5. [Digitar nota dos trabalhos](digitar-notas-dos-trabalhos)

### FLUXO-PRINCIPAL
1. Usuário acessa a tela de inserção das notas.
2. Sistema exibe a listagem de disciplinas (consulta protótipo anexo 1)
3. Usuário seleciona disciplina e turma
4. Sistema exibe aluno na turma selecionada
5. Usuário preenche os campos necessários
6. Sistema valida regra RN1 - Validar campos obrigatórios preenchidos
7. Usuário seleciona opção "Finalizar"
8. Sistema atualiza listagem de notas dos alunos

### FLUXOS ALTERNATIVOS
Alternativa ao passo 6 - {Validação da RN1}
1. Usuário deixa de preencher campos obrigatórios
2. Sistema exibe mensagem "Campos obrigatórios a serem preenchidos"
3. Sistema não atualiza as notas

### ESTRUTURA DE DADOS
**(Notas das Avaliações)**
1. [ALUNO](cadastro-aluno)
2. [TURMA](cadastro-turma)
3. [DISCIPLINA](cadastro-disciplina)
4. NOTAS

### REGRAS-DE-NEGOCIO
1. R1 - Valida campos obrigatórios há serem preenchidos

