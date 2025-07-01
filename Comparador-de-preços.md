Welcome to the Comparador-de-Pre-os wiki!

from dataclasses import dataclass, field

@dataclass
class Item:
    nome: str
    preco: float
    quantidade: float  # quantidade total da embalagem
    unidade: str       # exemplo: 'kg', 'g', 'un', 'L'

    @property
    def preco_unitario(self):
        return self.preco / self.quantidade

@dataclass
class Compra:
    itens: list[Item] = field(default_factory=list)

    def adicionar_item(self, item: Item):
        self.itens.append(item)

    def resumo_compra(self):
        # encontra menor preço por unidade
        melhor_unitario = min(item.preco_unitario for item in self.itens)
        economias = []
        for item in self.itens:
            economia = (item.preco_unitario - melhor_unitario) * item.quantidade
            economias.append((item, economia))
        return melhor_unitario, economias

    def relatorio(self):
        melhor_unitario, economias = self.resumo_compra()
        total_pago = sum(item.preco for item in self.itens)
        total_com_melhor = sum(melhor_unitario * item.quantidade for item in self.itens)
        total_economizado = total_pago - total_com_melhor

        print("\n--- Relatório da Compra ---")
        for item, econ in economias:
            print(f"{item.nome}: pagou R$ {item.preco:.2f}, unidade R$ {item.preco_unitario:.4f}, "
                  f"economizou R$ {econ:.2f}")
        print(f"\nTotal pago: R$ {total_pago:.2f}")
        print(f"Se comprasse tudo no menor unitário (R$ {melhor_unitario:.4f}), pagaria: R$ {total_com_melhor:.2f}")
        print(f"Você economizou na compra: R$ {total_economizado:.2f}")
        return total_economizado
