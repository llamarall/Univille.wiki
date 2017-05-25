 ### DESCRIÇÃO 
Efetuar enturmação de alunos em turmas disponíveis

### ATORES
1. Secretaria
2. Coordenador

### PRÉ-CONDIÇÕES
1.[Cadastro de Aluno](cadastro-aluno)
2.[Cadastro de Turma](cadastro-turma)

### FLUXO-PRINCIPAL
1. Acessar o Link "Enturmar Aluno"
2. Sistema mostra a listagem de turmas do ano letivo atual (Conforme protótipo anexo)
3. Usuário seleciona turma
4. Sistema exibe alunos já enturmados na turma selecionada
5. Usuário seleciona pesquisa de alunos 
6. Sistema mostra alunos que podem ser colocados na turma
7. Usuário seleciona aluno(s) a serem enturmados
8. Usuário clica em enturmar
9. Sistema atualiza listagem de alunos na turma
10. Usuário finaliza a enturmação
11. Sistema atualiza listagem de turmas com contadores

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
9. CPF

### REGRAS-DE-NEGOCIO
1. R1 - Valida numero maximo de alunos por turma
2. R2 - Não permitir enturmação de alunos com pendência na biblioteca
3. R3 - Não permitir enturmação de alunos com pendência financeira
