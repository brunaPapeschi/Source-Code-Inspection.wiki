	### Engenharia de Requisitos

Defeito : Informação estranha 
Nivel: Baixo
Descrição: A informação sobre a quantia total de dinheiro coletada não está espeficidada se é acessivel ao cliente ou apenas ao dono da maquina.

Defeito : Omissão 
Nivel: Alto
Descrição: Não está especificado se há um limite de passagens diponivel para venda.

Análise Casos de Uso

Defeito : Omissão
              Nível: Baixo
Descrição : Não é possivel saber se o cliente consegue comprar mais de uma passagem   por vez.

Defeito : Fato Incorreto
              Nível: Baixo
Descrição : O troco deveria ser retornado automaticamente se, o valor inserido na  maquina fosse superior ao valor do bilhete.

Defeito : Informação estranha
              Nível: Medio 
Descrição :O projeto não deixa claro o que seria  o “saldo atual”. Se está se refereindo       ao saldo total do maquina, ou alguma outra referencia de saldo.

Defeito : Omissão
              Nível: Alto
Descrição : O Projeto não especifica  uma alternativa se a maquina não tiver uma   combinação de notas para devolver de troco. A maquina deveria validar se há troco disponivel, quando necessário, antes de imprimir o ticket. 
 
Defeito : Omissão
              Nível:  Alto
Descrição : O  Projeto não especifica uma alternativa se a maquina não tiver papel para imprimir o bilhete do cliente.



      ###    Protótipos

Defeito : Omissão
              Nível: Alto
              Descrição : Não é  informado o valor do bilhete a ser comprado.

Defeito : Omissão
              Nível: medio
              Descrição : Não há opção de obter o extrato da compra realizada para fins do cliente.


Defeito : Incosistência  
              Nível: Alto
              Descrição : Não há  login para guardar o saldo de cada cliente. 


###    Diagrama de Seqüência

Defeito : Incosistência  
              Nível: Alto
              Descrição : Os diagramas não retornam o “produto “ solicitado pelo cliente. 
