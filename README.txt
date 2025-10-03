# Kit de Teste — Preview no WhatsApp (Capim)

## O que é
Um HTML simples com Open Graph (OG) + uma imagem 1200×630 para gerar o cartão de preview do WhatsApp quando o link for a primeira linha da mensagem.

## Como testar em 3 minutos
1) Publique esta pasta em qualquer hosting estático (Netlify, Vercel, GitHub Pages). O domínio precisa ser público (HTTPS).
2) Descubra a URL final (ex.: https://minha-pasta.netlify.app). 
3) Edite `index.html` e substitua **todas** as ocorrências de `[[ABSOLUTE_URL]]` pela sua URL (sem trailing slash) e `[[PARTNER_CODE]]` por um código do estabelecimento (ex.: BELEZA21). Reenvie o arquivo.
4) No WhatsApp, crie uma mensagem em que **a primeira linha** seja exatamente a URL pública (ex.: `https://minha-pasta.netlify.app`). O preview deve aparecer após alguns segundos.
5) Para compartilhar em massa, você pode usar a ação do próprio site (botão "Agendar via WhatsApp") que gera um `wa.me` com o texto já pronto para copiar.

## Dicas importantes
- O WhatsApp/Facebook cacheia previews. Para “forçar” atualização da imagem, acrescente um parâmetro no final da URL, por exemplo: `?v=2`.
- Mantenha a imagem em 1200×630 e o site acessível sem bloqueio/redirect.
- Alguns aparelhos só mostram preview depois de enviar no chat de rascunho; teste em um grupo piloto.
- Para rastrear origem, inclua `?ref=BELEZA21` na sua landing principal também.

## Exemplo de mensagem (para o dono enviar na lista dele)
(1ª linha) https://minha-pasta.netlify.app
Parceria com a Capim — avaliação odontológica com condições especiais.
Use o código: BELEZA21 e agende em 1 clique.

## Exemplo de link pronto (wa.me)
https://wa.me/?text=https%3A%2F%2Fminha-pasta.netlify.app%0A%0AParceria%20com%20a%20Capim%20%E2%80%94%20avalia%C3%A7%C3%A3o%20odontol%C3%B3gica%20com%20condi%C3%A7%C3%B5es%20especiais.%0AUse%20o%20c%C3%B3digo%3A%20BELEZA21%20e%20agende%20em%201%20clique.

## Próximos passos (quando validar)
- Microsite com botão “Compartilhar” usando Web Share API (envia texto+link pelo sistema).
- Personalização por parceiro (logo/nome) e analytics por `ref`/UTM.
- Template na WhatsApp Cloud API com cabeçalho de imagem (precisa opt-in).
