# Operação Presente — Oficina de Natal

Jogo original para transmissões interativas, em português. A cena é 3D em WebGL e não precisa de bibliotecas externas. Abra `index.html` em qualquer navegador moderno com WebGL habilitado. É possível hospedar o arquivo como site estático (GitHub Pages, por exemplo).

## Como jogar
- Clique no presente ou pressione **Espaço** para remover camadas com a ferramenta equipada.
- Pressione **R** ou clique em **Sortear ferramenta** para girar um carrossel horizontal. O item alinhado ao marcador central é equipado; a ferramenta desaparece durante o sorteio.
- Multiplicadores: 1,5×, 2×, 3×, 5×, 10× e 15×. Em 1,5×, os golpes alternam entre remover 1 e 2 camadas, preservando a média exata. O sorteio ponderado favorece ferramentas comuns (30%, 25%, 20%, 13%, 8%, 4%).
- Ative **Auto** para raspagens sequenciais. Use o modo live para ocupar a janela inteira do jogo, sem os controles de teste. A engrenagem discreta abre as configurações mesmo no modo live; use Esc ou a opção de saída do modo live para voltar.
- A versão de teste começa com 10 camadas. Configure a quantidade inicial de 1 a 99.999 na engrenagem; as preferências ficam no navegador.
- O carrossel cobre a largura da cena durante o sorteio de cerca de 1,5 segundo; o automático volta a raspar imediatamente. A câmera em primeira pessoa e o bloqueio de zoom acidental foram ajustados para celular.

## Recompensas 3D

Ao remover todas as camadas, é revelado um bichinho animado, com partículas e nome da raridade. O sorteio normal usa estas chances:

| Bichinho | Raridade | Chance |
|---|---|---:|
| Ursinho | Comum | 35% |
| Coelho | Incomum | 25% |
| Pinguim | Raro | 20% |
| Raposa | Épico | 12% |
| Urso polar | Lendário | 6% |
| Dragão dourado | Mítico | 2% |

O seletor **Recompensa de teste** permite visualizar qualquer modelo na próxima abertura, sem alterar as probabilidades do sorteio normal. Ele volta automaticamente para Aleatória após uma prévia.

## Interações configuráveis
A engrenagem abre um painel com oito ações, sem nomes fixos de presentes. Os nomes opcionais e as quantidades são salvos localmente no navegador.

| ID | Ação | Quantidade padrão |
|---|---|---:|
| increase1 | Adicionar camadas | 5 |
| increase2 | Adicionar camadas | 10 |
| increase3 | Adicionar camadas | 25 |
| decrease1 | Remover camadas | 1 |
| decrease2 | Remover camadas | 5 |
| decrease3 | Remover camadas | 10 |
| spin | Sortear ferramenta | — |
| open | Abrir presente instantaneamente | Todas as restantes |

Cada ação tem um botão **Testar**. As remoções diretas usam a quantidade escolhida e não o multiplicador da ferramenta. A raspagem manual permanece separada.

### Ponte para uma transmissão
O jogo não faz login ou conexão com o TikTok. O painel simula interações e expõe um adaptador JavaScript para futuras conexões autorizadas, por exemplo:

```js
window.PresenteLive.dispatch('increase1', 2, 'Espectador');
window.PresenteLive.dispatch('decrease2', 1, 'Espectador');
window.PresenteLive.dispatch('spin');
window.PresenteLive.dispatch('open');
window.PresenteLive.dispatch('reset');
// Quando o nome estiver configurado em uma única ação:
window.PresenteLive.dispatchGift('Nome do presente', 1, 'Espectador');
window.PresenteLive.getInteractions();
window.PresenteLive.getState();
```

Os eventos devem ser encaminhados para o cliente por uma integração autorizada e validada. Não existem credenciais, coleta de dados de espectadores ou automações de TikTok nesta versão.

A cena usa modelos, materiais e partículas procedurais originais, com um braço em primeira pessoa, embrulhos coloridos, floresta de Natal e animações.

## Interações na tela
Abaixo dos botões de som e configurações, o jogo lista as regras criadas no Projeto Daniel (mensagem `rules_sync`): presente ou gatilho, foto e efeito com a quantidade da regra. A lista só aparece com o jogo conectado e pode ser escondida nas configurações do jogo ou pela ferramenta "Interações na tela" do painel.

## Contagem antes de abrir
Quando as camadas chegam a zero, o presente segura por 5 segundos (0 a 120, nas configurações do jogo ou na ferramenta "Contagem antes de abrir" do painel; 0 desliga). Quem adicionar camadas nesse tempo impede a abertura. A ação "Abrir o presente na hora" ignora a contagem, mesmo com ela em andamento. Remoções feitas durante a contagem ficam na fila: valem se a abertura for impedida ou, senão, no próximo presente.

## Servidor da live acordado
Enquanto o jogo está conectado por código, ele acessa `/health` do conector do Projeto Daniel no Render a cada 5 minutos, para o plano grátis não dormir. Para ao desconectar ou fechar o jogo. Não evita reinícios do Render nem o limite mensal de horas.
