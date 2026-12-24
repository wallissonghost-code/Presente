# Operação Presente — Oficina de Natal

Jogo original para transmissões interativas, em português. A cena é 3D em WebGL e não precisa de bibliotecas externas. Abra `index.html` em qualquer navegador moderno com WebGL habilitado. É possível hospedar o arquivo como site estático (GitHub Pages, por exemplo).

## Como jogar
- Clique no presente ou pressione **Espaço** para remover camadas com a ferramenta equipada.
- Pressione **R** ou clique em **Sortear ferramenta** para girar um carrossel horizontal. O item alinhado ao marcador central é equipado; a ferramenta desaparece durante o sorteio.
- Multiplicadores: 1,5×, 2×, 3×, 5×, 10× e 15×. Em 1,5×, os golpes alternam entre remover 1 e 2 camadas, preservando a média exata. O sorteio ponderado favorece ferramentas comuns (30%, 25%, 20%, 13%, 8%, 4%).
- Ative **Auto** para raspagens sequenciais. Use o modo live para ocultar o painel de controle da captura e Esc para voltar.
- A versão de teste começa com 10 camadas. Configure a quantidade inicial de 1 a 99.999.
- O carrossel aparece sobre o presente apenas durante o sorteio e a revelação da ferramenta. A câmera em primeira pessoa e o bloqueio de zoom acidental foram ajustados para celular.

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

## Simulação de presentes
Rosa = raspagem; Sorteio = carrossel; Nevasca = +10 camadas; Foguete = −25; Novo presente = reset.

### Ponte para uma transmissão
A primeira versão não faz login ou conexão com o TikTok. O painel simula interações e expõe um adaptador JavaScript para futuras conexões autenticadas, por exemplo:

```js
window.PresenteLive.dispatch('rose', 3, 'Espectador');
window.PresenteLive.dispatch('roll', 1, 'Espectador');
window.PresenteLive.dispatch('ice', 1, 'Espectador');
window.PresenteLive.dispatch('rocket', 1, 'Espectador');
window.PresenteLive.dispatch('reset');
window.PresenteLive.getState();
```

Os eventos devem ser encaminhados para o cliente por uma integração autorizada e validada. Não existem credenciais, coleta de dados de espectadores ou automações de TikTok nesta versão.

A cena usa modelos, materiais e partículas procedurais originais, com um braço em primeira pessoa, embrulhos coloridos, floresta de Natal e animações.
