Welcome to the Concessionaria wiki!
const model = (id = ++ultimoId) => {
  let id_corretor = 0;

  if (corretor.read()) {
    id_corretor = parseInt(prompt("Digite o ID do Corretor: "));
  }

  let id_imoveis = 0;

  if (imoveis.read()) {
    id_imoveis = parseInt(prompt("Digite o ID do Imóvel: "));
  }

  let id_cliente = 0;

  if (cliente.read()) {
    id_cliente = parseInt(prompt("Digite o ID do Cliente: "));
  }

  if (
    corretor.show(id_corretor) &&
    imoveis.show(id_imoveis) &&
    cliente.show(id_cliente) &&
    corretor.show(id_corretor).id_corretora ==
    imoveis.show(id_imoveis).id_corretora
  ) {
    return {
      id,
      id_corretor,
      id_imoveis,
      id_cliente
    };
  }
  console.log("Dados inválidos!");
};