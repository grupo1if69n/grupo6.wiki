Casos de Teste

Módulo (M); Descrição (D); Roteiro (R); Resultado esperado (S)

Status: pronto para execução do teste (P) ; aguardar implementação (W)

***1.(P)***

(M): Cálculo funcional da estimativa de custo total (br.calc.CalculoEstimativa).

(D): Verificar se o cálculo da estimativa de custo total está sendo realizado corretamente.

(R1): Criar um Collection de objetos Conta (br.jpa.entity.Conta) por meio do cenário de teste 2 (método getCenarioTeste2 em teste.cenarios.CenarioTeste) e calcular a estimativa de custo total para este Collection (método calculoEstimativaTotal em br.calc.CalculoEstimativa).

(S1): A saída esperada é uma média aritmética simples dos valores (double cValor) de cada objeto Conta.

---

***2.(P)***

(M): Cálculo funcional da estimativa de custo individual (br.calc.CalculoEstimativa).

(D): Verificar se o cálculo da estimativa de custo individual está sendo realizado corretamente.

(R1): Criar um Collection de objetos UsuarioConta (br.jpa.entity.UsuarioConta) por meio do cenário de teste 3 (método getCenarioTeste3 em teste.cenarios.CenarioTeste) e calcular a estimativa de custo individual para este Collection (método calculoEstimativaIndividual em br.calc.CalculoEstimativa).

(S1): A saída esperada é uma média aritmética simples dos valores (double uCValor) de cada objeto UsuarioConta.

---

***3.(P)***

(M): Cálculo funcional da taxa de serviço igual (br.calc.TaxaServicoIgual)

(D): Verificar se o cálculo da taxa de serviço igual está sendo realizado corretamente

(R1): Criar um  objeto de Conta (br.jpa.entity.Conta) por meio do cenário de teste 1 (método getCenarioTeste1 em teste.cenarios.CenarioTeste) e atualizar os valores para este objeto Conta (método atualizarValores em br.calc.TaxaServicoIgual).

(S1): Ao atualizar os valores espera-se que o objeto de Conta seja completado com o valor total da conta e também os valores individuais a serem pagos por cada usuário da conta, todos estes valores já acrescidos da taxa de serviço. Avaliar se a taxa de serviço igual foi aplicada corretamente por meio de dois testes, o primeiro deve verificar se a soma dos valores individuais é igual ao valor total da conta, o segundo deve avaliar se o percentual da taxa de serviço foi aplicado corretamente sobre o valor total da conta.

---

***4.(P)***

(M): Cálculo funcional da taxa de serviço por consumo (br.calc.TaxaServicoPorConsumo)

(D): Verificar se o cálculo da taxa de serviço por consumo está sendo realizado corretamente

(R1): Criar um  objeto de Conta (br.jpa.entity.Conta) por meio do cenário de teste 1 (método getCenarioTeste1 em teste.cenarios.CenarioTeste) e atualizar os valores para este objeto Conta (método atualizarValores em br.calc.TaxaServicoPorConsumo).

(S1): Ao atualizar os valores espera-se que o objeto de Conta seja completado com o valor total da conta e também os valores individuais a serem pagos por cada usuário da conta, todos estes valores já acrescidos da taxa de serviço. Avaliar se a taxa de serviço por consumo foi aplicada corretamente por meio de dois testes, o primeiro deve verificar se a soma dos valores individuais é igual ao valor total da conta, o segundo deve avaliar se o percentual da taxa de serviço foi aplicado corretamente sobre o valor total da conta.

---

***5.(P)***

(M): Cálculo funcional de valor total e valor individual de uma Conta (br.calc.CalculoValores e br.calc.TaxaServicoIgual).

(D): Verificar se o cálculo do valor total é igual a soma de todos os valores individuais.

(R1): Criar um  objeto de Conta (br.jpa.entity.Conta) por meio do cenário de teste 1 (método getCenarioTeste1 em teste.cenarios.CenarioTeste) e calcular o valor total e os valores individuais para este objeto Conta (métodos calculoValorTotal e calculoValorIndividual em br.calc.TaxaServicoIgual).

(S1): Ao atualizar os valores espera-se que o objeto de Conta seja completado com o valor total da conta e também os valores individuais a serem pagos por cada usuário da conta.

---

***6.(P)***

(M): Cálculo funcional da média de gastos do Usuario (br.calc.CalculoMedia).

(D): Verificar se o cálculo da média de gastos do Usuario está sendo realizado corretamente.

(R1): Criar um Collection de objetos UsuarioConta (br.jpa.entity.UsuarioConta) por meio do cenário de teste 3 (método getCenarioTeste3 em teste.cenarios.CenarioTeste) e calcular a média de gastos para este Collection (método calculoMedia em br.calc.CalculoMedia).

(S1): A saída esperada é uma média aritmética simples dos valores (double uCValor) de cada objeto UsuarioConta.

---

**7.(P)** 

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