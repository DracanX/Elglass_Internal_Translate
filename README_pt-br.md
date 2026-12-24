# ✨ Elglass Internal Translate

**O Guild Wars 2 em português — na hora em que você está jogando.**

Elglass Internal Translate é um addon de tradução para Guild Wars 2 que acompanha
o jogador: diálogos, objetivos de missão, itens, a interface toda, legendas de
cutscene e nomes aparecem em português **sem fechar e abrir janela** e **sem
recarregar a tela**.

Feito por **DracanX** · © 2026 DracanX — todos os direitos reservados.

🌐 **[English (main)](./README.md)** · Português (Brasil)

---

## 🎮 O que ele faz por você

| | Recurso | Em poucas palavras |
|---|---|---|
| 💬 | **Diálogos e conversas** | A fala do NPC, as opções e os textos de interação aparecem em português. |
| 🧭 | **Missões, corações e objetivos** | O texto do diário e o que aparece na tela são traduzidos. |
| 🎬 | **Legendas de cutscene** | O subtítulo da cena é traduzido junto com a fala. |
| 🖥️ | **A interface do jogo** | Menus, botões, opções, avisos e rótulos. |
| 🎒 | **Itens, armas, armaduras, tintas, mapas, conquistas…** | Todos os nomes e descrições que você vê na tela. |
| 👤 | **Nomes que o jogo conhece** | NPCs, criaturas, habilidades, regiões, waypoints, pontos de interesse. |
| ⚡ | **Tradução em tempo real** | Assim que a tradução chega, o texto **que já está na tela se atualiza sozinho** — não precisa clicar em nada. |
| 🧠 | **Memória que aprende** | O que já foi traduzido uma vez é mostrado em português na hora, para sempre. Quanto mais você joga, mais completo e instantâneo o addon fica. |
| 🌐 | **Tradução da comunidade** | Um pacote de traduções compartilhadas que o addon baixa sozinho (uma vez por dia, só o que mudou). |
| 🈯 | **Glossário do jeito certo** | Termos do jogo traduzidos corretamente (convites, menu de desmanche, faixas de raridade…), não ao pé da letra. |
| 🎛️ | **Você escolhe o que traduzir** | Categorias ligáveis uma por uma: armas, armaduras, conquistas, mapas, tintas… e até a interface inteira. |
| 🔒 | **Privacidade em primeiro lugar** | Tudo acontece no seu computador, dentro do jogo. Nada é enviado para ninguém. |

---

## 🧩 Como ele trabalha (sem complicação)

1. **Escuta o jogo.** Sempre que o jogo prepara um texto para mostrar — uma fala, um item, um botão — o addon percebe.
2. **Já conhece?** Se aquela tradução já está na sua memória, ela é entregue na hora.
3. **Não conhece?** Ele pede ao **tradutor** (que trabalha em segundo plano, sem travar o jogo) e guarda a resposta.
4. **Chegou!** Quando a tradução fica pronta, o addon pede ao próprio jogo que redesenhe aquele texto. A janela que estava aberta muda para o português, sozinha.
5. **Aprendeu.** A tradução fica guardada. Da próxima vez, aquele texto já sai em português na velocidade do primeiro passo.

---

## 🚀 Cada recurso em detalhe

### ⚡ Texto em tempo real
O recurso mais esperado: diálogos, objetivos de missão, a interface e as legendas de
cutscene são atualizados **assim que a tradução chega**, sem fechar e reabrir a
janela e sem repetir a cena. É uma opção experimental e fica desligada de
fábrica — ligue **“Texto em tempo real (experimental)”** na janela do addon para
usar.

### 🧠 Memória que aprende
Toda tradução entregue é guardada no seu computador. Textos repetidos (o mesmo item,
a mesma fala, o mesmo rótulo de menu) passam a sair em português instantaneamente —
mesmo quando o tradutor automático não está ligado.

### 🎛️ Você escolhe o que traduzir
Cada **nome e título** pertence a uma categoria, e cada categoria tem sua caixinha na
janela do addon. As principais:

- **Interface:** UI (menus, botões, opções, avisos)
- **Equipamentos e itens:** Armas, Armaduras, Consumíveis, Contêineres, Troféus, Berloques, Capas, Bolsas, Chaves, Relíquias, Ferramentas, Dispositivos, Materiais de fabricação, Componentes de melhoria, Minipets, Ferramentas de coleta, Módulos de jade, Núcleos de energia
- **Progresso:** Conquistas, Títulos, Maestrias, Expansões e Living World
- **Mundo:** Mapas, Regiões, Setores, Pontos de interesse, Waypoints, Vistas
- **Personagem:** Habilidades, Traços, Especializações, Raças, Profissões, Mascotes (ranger)
- **Combate:** Bênçãos (buffs), Condições (debuffs), Efeitos
- **Aparência e extras:** Tintas, Trajes, Visuais de montaria, Finalizadores, Novidades, Moedas e insígnias, Melhorias de guilda, Habilidades de WvW
- **Nomes de NPC**

Desligar uma caixinha deixa **só aquele grupo de nomes** em inglês — o texto das
descrições e falas continua em português. Passe o mouse sobre a caixinha: ela mostra
o nome original da categoria e explica o que entra nela.

### 🈯 Glossário à mão
O tradutor automático não conhece o universo do jogo. O glossário corrige isso antes
de qualquer outra coisa: `Party Invite` vira **“Convite para grupo”**, não “Convidar
para festa”; o menu de desmanche e as faixas de raridade (`Fine` → **Incomum**,
`Masterwork` → **Obra-prima**, `Rare` → **Raro**…) também vêm dele.

É um arquivo simples, `glossario.tsv`, na pasta do addon: uma linha por termo, com o
texto em inglês e a tradução separados por uma tabulação. O começo do arquivo traz
as instruções de como editá-lo. Você pode acrescentar, tirar ou corrigir termos
quando quiser — é a primeira fonte consultada e tem a última palavra sobre tudo.

### 🌐 Tradução da comunidade
Além da sua memória pessoal, o addon usa um pacote de traduções compartilhadas com a
comunidade. Vem **ligado de fábrica**: na janela do addon a caixa **“Baixar
traduções do repositório”** já está marcada — o addon confere uma vez por dia, baixa
só o que mudou e guarda. Se preferir não usar, é só desmarcar. Também dá para
preferir a tradução da comunidade à sua memória local, e **voltar à versão
anterior** num clique, se alguma atualização não agradar.

### 🤝 Colaborar (vem marcado, e só no seu computador)
A caixa **“Colaborar com a tradução da comunidade”** também já vem marcada: o addon
vai juntando, num arquivo no seu computador, as traduções que você tem e a
comunidade ainda não. **Nada é enviado pela internet** — você decide o que fazer com
o arquivo. Desmarque se não quiser colaborar.

### 🔄 Catálogos sempre frescos
O jogo ganha conteúdo novo o tempo todo. O addon pode atualizar sozinho o
reconhecimento de itens, nomes e mapas (por padrão, a cada 7 dias), e você também
pode forçar a hora que quiser no botão **“Atualizar agora”**.

### 🪟 A janela do addon
Na página do addon no Nexus você vê, de relance:

- o **estado** do tradutor (executando, parado…), da memória e da captura de texto;
- **três contadores**: textos únicos encontrados, traduções recebidas e quantas vezes
  o texto traduzido já apareceu na tela;
- as caixinhas de **exibição** — **Mostrar texto traduzido**, **Pausar traduções**,
  **Texto em tempo real** e **Varrer a memória do jogo**;
- as caixinhas de **Nomes e títulos**, por categoria;
- os cartões de **Tradução da comunidade**, **Catálogos** e **Tradutor**, com botões
  como **Iniciar / Parar / Reiniciar**, **Testar tradução**, **Abrir pasta**,
  **Atualizar agora**, **Verificar agora** e **Voltar à tradução anterior**.

O addon também registra um atalho no Nexus — **Mostrar texto traduzido** — que você
pode associar a uma tecla e usar para ligar e desligar a tradução na tela, na hora.

---

## 🔒 Privacidade

- Tudo roda **no seu computador**. O addon não tem servidor e não manda seus dados
  para lugar nenhum.
- O tradutor é um programa que você mesmo tem instalado (a pasta `ptbr` já vem junto
  no pacote). O addon só conversa com ele.
- A tradução da comunidade vem ligada de fábrica; desmarque **“Baixar traduções
  do repositório”** e o addon não fala com a rede para isso.
- Colaborar também vem marcado e, mesmo assim, o addon apenas escreve um arquivo
  no seu computador.

---

## 📦 Como instalar

1. Tenha o **Nexus** instalado (o gerenciador de addons de Guild Wars 2).
2. Baixe a versão mais recente em **Releases**.
3. Copie o conteúdo para a pasta `addons` do jogo, mantendo a pasta junto com o
   arquivo do addon:

   - `elglass_internal_translate.dll`
   - `elglass_internal_translate/` (com os catálogos, o atualizador e o tradutor pt-BR)

4. Abra o jogo e ative **Elglass Internal Translate** na lista de addons do Nexus.
5. Abra a página do addon (Configure): o tradutor deve aparecer como *Executando*.
   Clique em **Testar tradução** para confirmar que está tudo funcionando.

Pronto. Entre no jogo e jogue normalmente — quanto mais você joga, mais completo o
addon fica.

---

## ❓ Perguntas frequentes

**Vou sentir o jogo mais pesado?**
Não. A captura de texto é leve. A única opção pesada é **“Varrer a memória do jogo”**,
que vem desligada e existe só para o caso de você querer procurar textos que o jogo
não entrega sozinho.

**Na primeira vez a tradução demora?**
Um pouco: o addon ainda não conhece nada. Cada texto novo é pedido ao tradutor e
guardado. A partir daí ele é instantâneo.

**Tem algum termo que traduziu errado?**
Acrescente o termo ao `glossario.tsv`, na pasta do addon (uma linha: inglês,
tabulação, tradução), e ele passa a valer na próxima vez que o addon carregar. O
glossário tem prioridade sobre todo o resto.

**Dá para usar outro tradutor?**
Dá. Cada subpasta de `tradutor/`, na pasta do addon, é um tradutor; o arquivo
`tradutor.toml` dela diz o nome que aparece na lista e qual programa deve ser
iniciado (`name` e `command`). O próprio arquivo explica como editá-lo: copie a
pasta com outro nome, aponte `command` para o seu programa e reabra a página do
addon.

**Preciso de internet para usar?**
Não. A memória e o tradutor funcionam offline. Só a tradução da comunidade e a
atualização dos catálogos usam a internet — as duas vêm ligadas de fábrica e podem
ser desligadas na janela do addon.

**Alguma coisa minha é enviada para fora?**
Não. Veja a seção **Privacidade** acima.

**Quero deixar a interface em inglês, mas o resto em português.**
Desmarque a caixinha **UI (interface do jogo)** na janela do addon.

**Quero ver o texto original de um item.**
Desmarque a categoria dele (por exemplo **Armas**) ou aperte o atalho **Mostrar texto
traduzido**, que alterna a exibição na hora.

---

## 📝 Créditos, licença e avisos

**Elglass Internal Translate** foi criado e é mantido por **DracanX**.
© 2026 DracanX — todos os direitos reservados.

**Licença:** uso livre para qualquer finalidade **não comercial** — pode usar, copiar e
redistribuir (inclusive forks e espelhos no GitHub), desde que a licença e os avisos de
autoria acompanhem cada cópia e nada seja cobrado. Uso comercial, modificação dos
binários e engenharia reversa são proibidos. O código-fonte não é licenciado.
Texto completo: [LICENSE](LICENSE) (inglês) · [LICENSE.pt-BR](LICENSE.pt-BR) (português),
baseado na PolyForm Noncommercial License 1.0.0.

Este projeto não é afiliado à ArenaNet, à NCSOFT nem ao Nexus/Raidcore.GG.
Guild Wars 2 é marca de seus respectivos titulares.

Se o addon te ajuda a curtir mais o jogo, considere apoiar o desenvolvimento — é o
ícone de apoio dentro da janela do addon. 💚
