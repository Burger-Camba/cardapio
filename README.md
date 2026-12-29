# Cardápio digital – Burger Camba

Página única (sem mensalidade, sem servidor) com cardápio, carrinho e envio do pedido pelo WhatsApp.

## Como publicar no GitHub Pages
1. Crie uma conta em github.com (se ainda não tiver) e clique em **New repository**.
2. Nome sugerido: `cardapio` · deixe **Public** · clique em **Create repository**.
3. Clique em **uploading an existing file** e arraste **o conteúdo desta pasta** (o arquivo `index.html`, este `README.md` e a pasta `img`). Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha **main** e a pasta **/(root)** → **Save**.
5. Em 1 a 2 minutos o endereço aparece no topo da página, no formato:
   `https://SEU-USUARIO.github.io/cardapio/`

## Como editar
Abra o `index.html` no próprio GitHub (ícone de lápis) e procure o bloco **CONFIGURAÇÃO**:
- `whatsapp`: número que recebe os pedidos (só dígitos, com 55 + DDD).
- `ifood` / `noventaenove`: links das lojas nos apps (deixe `""` para esconder o botão).
- `horario`: dias e horário (mostra "Aberto agora" / "Fechado agora").

Logo abaixo está a lista **MENU**: para mudar preço, nome ou descrição, edite a linha do item e salve (**Commit changes**). Fotos ficam na pasta `img` (use o mesmo nome do arquivo para trocar uma foto).
