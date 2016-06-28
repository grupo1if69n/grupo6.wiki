Casos de Teste

Módulo (M); Descrição (D); Roteiro (R); Resultado esperado (S)

Status: pronto para execução do teste (P) ; aguardar implementação (W)

**1. (P)**

(M): Inserir o cálculo total da conta

(D): Verificar se o sistema está calculando corretamente o valor total da conta para todos os itens inseridos

(R1): O usuário deve informar um novo item a ser inserido na lista de itens consumidos

(S1): O sistema deve apresentar o valor total da conta, que já contém 0 ou mais itens, acrescida do valor do novo item



----------------------------------------------------------------------------------------------------------

**2. (P)**

(M): Inserir o cálculo de taxas de serviço

(D): Verificar se o sistema está calculando corretamente o valor total da conta para todos os itens inseridos levando em consideração as taxas de serviços

(R1): O usuário deve informar o valor da taxa (em %)

(S1): O sistema deve apresentar o valor total da conta acrescida da taxa de serviço informada pelo usuário

----------------------------------------------------------------------------------------------------------

**3.(P)** 

(M1): Inserir o cálculo de acordo com o consumo de cada usuário. 

(D): Verificar se o sistema está realizando corretamente a divisão do total da conta de acordo com o que cada usuário consumiu.

(R1):
   1. O usuário deverá criar uma conta de nome "Costela"
   2. O usuário deverá cadastrar os usuários com os nomes: "User1", "User2" e "User3";	
   3. O usuário deverá inserir o produto "Porção: Batata Frita";
   4. O usuário deverá inserir "User1" e "User3" na inserção das pessoas que irão compor a divisão do item;
   5. O usuário deverá atribuir o preço "30.00";
   6. O usuário deverá inserir o produto "Porção: Frango empanado";
   7. O usuário deverá inserir "User2" e "User3" na inserção das pessoas que irão compor a divisão do item;
   8. O usuário deverá atribuir o preço "35.00";
   9. O usuário deverá inserir o produto "Torre de Chopp";
   10. O usuário deverá inserir todos os usuários para compor a divisão do item;
   11. O usuário deverá atribuir o preço "40.00";
   12. O usuário deverá encerrar a conta;
   13. Inserir o valor de 10% de taxa de serviço;
   14. Somar os valores de consumo de cada usuário.
   15. Comparar com o valor total da conta.   	

(S1):o sistema deverá calcular o valor total para cada usuário de acordo com os itens que o mesmo consumiu e terá como base o valor total da conta, assim, a soma dos valores individuais deve ser o mesmo do total da conta. 

(R2): Seguir o mesmo roteiro (R1), porém desta vez, sem realizar a comparação entre a soma dos valores individuais e o total da conta, apenas os valores individuais de cada um dos usuários devem ser comparados de acordo com S2.

(S2): o sistema deverá calcular o valor total para cada usuário de acordo com os itens que o mesmo consumiu. Além disso, o sistema deverá gerar uma tela com todos os usuários da mesa e os valores que cada um deverá pagar. Para esse caso, o preço a ser pago para cada usuário deverá ser (ignorar desvio de 0.01 na comparação dos valores):

	- User 1: 31.16
	- User 2: 33.91
	- User 3: 50.42


----------------------------------------------------------------------------------------------------------

***4.(W)***

(M):  

(D): 

(R1):

 

(S1): 

# Cenários de teste:
**Cenário de teste 1:**

---

**Cenário de teste 2:**

---

**Cenário de teste 3:**


