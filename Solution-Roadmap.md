A princípio tive muitos problemas com os ambientes.
Para contornar isso vamos:

# Rodar o Contriever:
* Recuperar os documentos e concatená-los para cada query do ASQA
* Recuperar Top-10 (para poder misturar depois e usar Top-x)

# Rodar o sumarizador nos documento recuperados:
* Criar resumo dos documentos
* Salvar num arquivo separado

# Rodar o Llama 
(necessário conferir quantos tokens cada modelo aceita):
* Criar um resumo/summary rescunho

# Concatenar os resultados em um documento só

# Rodar o Llama para gerar o sumário final usando o arquivo gerado acima

# Rodar o FACTScore num ambiente separado.