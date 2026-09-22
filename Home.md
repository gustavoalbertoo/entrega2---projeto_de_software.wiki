# N1 - Entrega 2 - Diagrama de Classes de Domínio

Turma: 04P

## Participantes do grupo:

Nome: Gustavo Rodrigues Alberto   
RA: 10738010

Nome: Gabriel Mello Aristides   
RA: 10736402

## Diagrama de Classes de Domínio em PNG
<img width="2720" height="1620" alt="diagrama-classes-minha-refeicao (1)" src="https://github.com/user-attachments/assets/6350ceeb-b313-4f83-a73e-44897ef320cd" />

Em Mairmad

classDiagram
direction TB
class Assinante {
-nome: String
-celular: String
}
class PreferenciaAlimentar {
-tipo: String
}
class PlanoAssinatura {
-nome: String
-quantidadeRefeicoes: int
-periodicidade: String
-valor: Decimal
}
class Assinatura {
-status: String
-numeroProtocolo: String
-dataContratacao: Date
-previsaoPrimeiraEntrega: Date
}
class EnderecoEntrega {
-cep: String
-logradouro: String
-numero: String
-complemento: String
-bairro: String
-cidade: String
-estado: String
}
class Pedido {
-status: String
-dataPedido: Date
}
class ItemPedido {
-quantidade: int
}
class Cardapio {
-dataInicio: Date
-dataFim: Date
}
class ItemCardapio {
<<abstract>>
-nome: String
-descricao: String
-calorias: int
}
class PratoPrincipal
class Acompanhamento
class Sobremesa
class Pagamento {
-valor: Decimal
-dataPagamento: Date
-status: String
-codigoAutorizacao: String
}
class CartaoCredito {
-numero: String
-nomeTitular: String
-validade: String
-bandeira: String
}
class OperadoraCartaoCredito {
-nome: String
}
Assinante "1" -- "0.." Assinatura : contrata
Assinante "1" -- "0.." PreferenciaAlimentar : informa
Assinante "1" -- "0.." CartaoCredito : possui
Assinatura "0.." -- "1" PlanoAssinatura : segue
Assinatura "1" -- "1" EnderecoEntrega : entrega em
Assinatura "1" -- "1" Pedido : possui
Assinatura "1" -- "1" Pagamento : gera
Pedido "1" -- "1.." ItemPedido : contém
ItemPedido "0.." -- "1" ItemCardapio : refere-se a
Cardapio "1" o-- "1.." ItemCardapio : oferece
ItemCardapio "0.." -- "0.." PreferenciaAlimentar : atende
ItemCardapio <|-- PratoPrincipal
ItemCardapio <|-- Acompanhamento
ItemCardapio <|-- Sobremesa
Pagamento "0.." -- "1" CartaoCredito : utiliza
Pagamento "0..*" -- "1" OperadoraCartaoCredito : autorizado por