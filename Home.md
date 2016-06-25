Casos de Teste

Módulo (M); Descrição (D); Roteiro (R); Resultado esperado (S)

Status: pronto para execução do teste (P) ; aguardar implementação (W)

**1. (W)**

(M): Inserir o cálculo total da conta

(D): Verificar se o sistema está calculando corretamente o valor total da conta para todos os itens inseridos

(R1): O usuário deve informar um novo item a ser inserido na lista de itens consumidos

(S1): O sistema deve apresentar o valor total da conta, que já contém 0 ou mais itens, acrescida do valor do novo item



----------------------------------------------------------------------------------------------------------

**2. (W)**

(M): Inserir o cálculo de taxas de serviço

(D): Verificar se o sistema está calculando corretamente o valor total da conta para todos os itens inseridos levando em consideração as taxas de serviços

(R1): O usuário deve informar o valor da taxa (em %)

(S1): O sistema deve apresentar o valor total da conta acrescida da taxa de serviço informada pelo usuário

----------------------------------------------------------------------------------------------------------

**3.(W)** 

(M1): Inserir o cálculo de acordo com o consumo de cada usuário. 

(D): Verificar se o sistema está realizando a divisão do total da conta de acordo com o que cada usuário consumiu.

(R1):


   1. O usuário deverá cadastrar 6 usuários na aplicação.	
   2. O usuário deverá inserir o produto "Porção: Batata Frita";
   3. O usuário deverá inserir todos os usuários para compor a divisão do item;
   4. O usuário deverá atribuir o preço "30.00";
   5. O usuário deverá inserir o produto "Porção: Frango empanado";
   6. O usuário deverá inserir todos os usuários para compor a divisão do item;
   7. O usuário deverá atribuir o preço "35.00";
   8. O usuário deverá inserir o produto "Torre de Chopp";
   9. O usuário deverá inserir todos os usuários para compor a divisão do item;
   10. O usuário deverá atribuir o preço "40.00";
   11. O usuário deverá encerrar a conta;
   12. Inserir o valor de 10% de taxa de serviço;  	

(S1): o sistema deverá calcular o valor total para cada usuário de acordo com os itens que o mesmo consumiu. Além disso, o sistema deverá gerar uma tela com todos os usuários da mesa e os valores que cada um deverá pagar. Para esse caso, o preço a ser pago para cada usuário deverá ser 19.25.

(R2):


   1. O usuário deverá cadastrar os usuários com os nomes: "User1", "User2" e "User3"; 		
   2. O usuário deverá inserir o produto "Porção: Batata Frita";
   3. O usuário deverá inserir "User1" e "User3" na inserção das pessoas que irão compor a divisão do item;
   4. O usuário deverá atribuir o preço "30.00";
   5. O usuário deverá inserir o produto "Porção: Frango empanado";
   6. O usuário deverá inserir "User2" e "User3" na inserção das pessoas que irão compor a divisão do item;
   7. O usuário deverá atribuir o preço "35.00";
   8. O usuário deverá inserir o produto "Torre de Chopp";
   9. O usuário deverá inserir todos os usuários para compor a divisão do item;
   10. O usuário deverá atribuir o preço "40.00";
   11. O usuário deverá  encerrar a conta;
   12. Inserir o valor de 10% de taxa de serviço;  	


(S2): o sistema deverá calcular o valor total para cada usuário de acordo com os itens que o mesmo consumiu. Além disso, o sistema deverá gerar uma tela com todos os usuários da mesa e os valores que cada um deverá pagar. Para esse caso, o preço a ser pago para cada usuário deverá ser:

	- User 1: 31.83
	- User 2: 34.33
	- User 3: 49.34


----------------------------------------------------------------------------------------------------------

**4. (W)**

(M): Inserir um produto 

(D): Verificar se a inserção de um produto na conta é realizada com êxito.

(R1):

    1. Executar a parte pertinente ao CRUD produto do arquivo "scriptTest.sql";
    2. Obter a conta de id = 100 criada no banco pelo script;
    3. Obter os usuários desta conta (dica: ver entidades UsuarioConta e Conta);
    4. Criar um produto de nome: "TesteJUnitCRUD" e valor = 100.00;
    5. Atribuir ao produto todos os usuários da conta;
    6. Persistir no banco de dados a partir do método "create(Produto p)" de ProdutoJPAController.

(S1): É esperado que o método "create(Produto p)" de ProdutoJPAController insira com sucesso o dado. Para isso ele deve retornar "true".

------------------------------------------------------------------------------------------------------------

**5. (W)**

(M): Editar um produto 

(D): Verificar se um produto na conta é atualizado com êxito.

(R1):

    1. Executar a parte pertinente ao CRUD produto do arquivo "scriptTest.sql";
    2. Obter a conta de id = 100 criada no banco pelo script;
    3. Criar um produto de nome: "TesteEditCRUD" e valor = 50.00;
    4. Atribuir ao produto todos os usuários da conta;
    5. Persistir no banco de dados a partir do método "create(Produto p)" de ProdutoJPAController.
    6. Alterar o nome do produto para:"TesteJUnitCRUDEdited" e valor 30.00;
    7. Persistir no banco de dados a partir do método "edit(Produto p)" de ProdutoJPAController. 

(S1): É esperado que o método "edit(Produto p)" de ProdutoJPAController atualize os dados com sucesso. Para isso ele deve retornar "true". 

------------------------------------------------------------------------------------------------------------
**6. (W)**

(M): Excluir um produto 

(D): Verificar se a exclusão de um produto na conta é realizada com êxito.

(R1):

    1. Executar a parte pertinente ao CRUD produto do arquivo "scriptTest.sql";
    2. Obter a conta de id = 100 criada no banco pelo script;
    3. Obter os usuários desta conta (dica: ver entidades UsuarioConta e Conta);
    4. Criar um produto de nome: "TesteDeleteCRUD" e valor = 30.00;
    5. Atribuir ao produto todos os usuários da conta;
    6. Excluir do banco de dados a partir do método "destroy(int id)" de ProdutoJPAController passando o ID do produto.

(S1): É esperado que o método "destroy(int id)" de ProdutoJPAController exclua com sucesso o dado. Para isso ele deve retornar "true".

------------------------------------------------------------------------------------------------------------

**7. (W)**

(M): Consultar um produto 

(D): Verificar se a consulta de um produto na conta é realizada com êxito.

(R1):

    1. Executar a parte pertinente ao CRUD produto do arquivo "scriptTest.sql";
    2. Obter a conta de id = 100 criada no banco pelo script;
    3. Obter os usuários desta conta (dica: ver entidades UsuarioConta e Conta);
    4. Criar um produto de nome: "TesteConsultaCRUD" e valor = 40.00;
    5. Atribuir ao produto todos os usuários da conta;
    6. Buscar no banco de dados a partir do método "find(int id)" de ProdutoJPAController passando o ID do produto.

(S1): É esperado que o método "find(int id)" de ProdutoJPAController retorne com sucesso um objeto. Para isso, sua resposta deve ser diferente de null.


(R2):

    1. Executar a parte pertinente ao CRUD produto do arquivo "scriptTest.sql";
    2. Obter a conta de id = 100 criada no banco pelo script;
    3. Buscar no banco de dados a partir do método "find(int id)" de ProdutoJPAController passando o ID do produto com o valor de "-1".

(S2): É esperado que o método "find(int id)" de ProdutoJPAController não encontre um objeto na base. Para isso, sua resposta deve ser "null".
