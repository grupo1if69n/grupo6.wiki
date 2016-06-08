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
   1 - O usuário deverá cadastrar 6 usuários na aplicação.	
   2 - O usuário deverá selecionar a opção "Adicionar";
   3 - Na janela de inserção, usuário deverá digitar o produto "Porção: Batata Frita", no campo "Item";
   4 - O usuário deverá selecionar a opção "Todos" na inserção das pessoas que irão compor a divisão do item;
   5 - O usuário deverá informar o preço "30.00" no campo "Preço";
   6 - O usuário deverá clicar na opção "concluir".

   7 - Na aba "Conta", O usuário deverá selecionar novamente a opção "Adicionar";
   8 - Na janela de inserção, usuário deverá digitar o produto "Porção: Frango empanado", no campo "Item";
   9 - O usuário deverá selecionar a opção "Todos" na inserção das pessoas que irão compor a divisão do item;
   10 - O usuário deverá informar o preço "35.00" no campo "Preço";
   11 - O usuário deverá clicar na opção "concluir".

   12 - Na aba "Conta", O usuário deverá selecionar novamente a opção "Adicionar";
   13 - Na janela de inserção, usuário deverá digitar o produto "Torre de Chopp", no campo "Item";
   14 - O usuário deverá selecionar a opção "Todos" na inserção das pessoas que irão compor a divisão do item;
   15 - O usuário deverá informar o preço "40.00" no campo "Preço";
   16 - O usuário deverá clicar na opção "concluir".

   17 - Na aba "Conta", o usuário deverá selecionar a opção "Encerrar Conta".
   18 - Inserir o valor de 10% no campo "Taxa de serviço".
   19 - Após a exibição do valor total da conta, o usuário deverá clicar na opção "Dividir".  	

(S1): o sistema deverá calcular o valor total para cada usuário de acordo com os itens que o mesmo consumiu. Além disso, o sistema deverá gerar uma tela do tipo modal com todos os usuários da mesa e os valores que cada um deverá pagar. Para esse caso, o preço a ser pago para cada usuário deverá ser 19.25.

(R2):

   1 - O usuário deverá se cadastrar na aplicação com o nome "User1"
   2 - O usuário deverá cadastrar mais 2 usuários com os nomes: "User2" e "User3", respectivamente. 		
   3 - Na aba "Conta", o usuário deverá selecionar a opção "Adicionar";
   4 - Na janela de inserção, usuário deverá digitar o produto "Porção: Batata Frita", no campo "Item";
   5 - O usuário deverá inserir "User1" e "User3" na inserção das pessoas que irão compor a divisão do item;
   6 - O usuário deverá informar o preço "30.00" no campo "Preço";
   7 - O usuário deverá clicar na opção "concluir".

   8 - Na aba "Conta", O usuário deverá selecionar novamente a opção "Adicionar";
   9 - Na janela de inserção, usuário deverá digitar o produto "Porção: Frango empanado", no campo "Item";
   10 - O usuário deverá inserir "User2" e "User3" na inserção das pessoas que irão compor a divisão do item;
   11 - O usuário deverá informar o preço "35.00" no campo "Preço";
   12 - O usuário deverá clicar na opção "concluir".

   13 - Na aba "Conta", O usuário deverá selecionar novamente a opção "Adicionar";
   14 - Na janela de inserção, usuário deverá digitar o produto "Torre de Chopp", no campo "Item";
   15 - O usuário deverá selecionar a opção "Todos" na inserção das pessoas que irão compor a divisão do item;
   16 - O usuário deverá informar o preço "40.00" no campo "Preço";
   17 - O usuário deverá clicar na opção "concluir".

   18 - Na aba "Conta", o usuário deverá selecionar a opção "Encerrar Conta".
   19 - Inserir o valor de 10% no campo "Taxa de serviço".
   20 - Após a exibição do valor total da conta, o usuário deverá clicar na opção "Dividir".


(S2): o sistema deverá calcular o valor total para cada usuário de acordo com os itens que o mesmo consumiu. Além disso, o sistema deverá gerar uma tela do tipo modal com todos os usuários da mesa e os valores que cada um deverá pagar. Para esse caso, o preço a ser pago para cada usuário deverá ser:

	- User 1: 31.83
	- User 2: 34.33
	- User 3: 49.34


----------------------------------------------------------------------------------------------------------

**4. (W)**

(M):

(D): 

(R1): 

(S1):

