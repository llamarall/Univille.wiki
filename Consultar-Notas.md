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
4. [Digitar notas das avaliações](digitar-notas-das-avaliações)
5. [Digitar notas dos trabalhos](digitar-notas-dos-trabalhos)

### FLUXO-PRINCIPAL
1. Usuário acessa a tela de consulta das notas.
2. Usuário seleciona disciplina e turma
3. Sistema exibe a listagem de trabalhos e avaliações para turma selecionada (consulta protótipo anexo 1)
4. Usuário seleciona trabalho ou avaliação
5. Sistema valida regra RN1 - Valida trabalho ou avaliação já esta com a nota
6. Sistema mostra a nota para o usuário
7. Usuário seleciona a opção finalizar

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5 - {Validação da RN1}
1. Usuário seleciona trabalho ou avaliação ainda sem nota
2. Sistema exibe mensagem "Trabalho ou Avaliação seleciona ainda não tem nota"
3. Sistema não mostra as notas

### ESTRUTURA DE DADOS
**(Consulta notas das avaliações ou trabalhos)**
1. [ALUNO](cadastro-aluno)
2. [TURMA](cadastro-turma)
3. [DISCIPLINA](cadastro-disciplina)
4. TRABALHO OU AVALIAÇÃO

### REGRAS-DE-NEGOCIO
1. R1 - Valida trabalho ou avaliação já esta com a nota 

