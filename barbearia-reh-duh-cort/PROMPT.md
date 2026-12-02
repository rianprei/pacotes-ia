# Tarefa: criar o site de 1 página da Barbearia Reh duh cort

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Reh duh cort" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 12 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996404416?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Deixe ~90px de espaço no fim da página para o botão flutuante não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela ou estiver muito escura/borrada, NÃO use. Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use até 12 da lista "AVALIAÇÕES PARA O SITE", na ordem dada. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre 5 estrelas, a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Reh+duh+cort/data=!4m7!3m6!1s0x952735e6780f4d99:0xc05dd6b019aa56c1!8m2!3d-27.6146284!4d-48.6671935!16s%2Fg%2F11ldqd564q!19sChIJmU0PeOY1J5URwVaqGbDWXcA
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Reh duh cort — Barbearia em Brejaru</title>, e tags Open Graph:
    og:title = "Barbearia Reh duh cort — Barbearia em Brejaru"
    og:description = "5,0 estrelas no Google com 12 avaliações. Brejaru, Palhoça."
    og:image = "https://barbearia-reh-duh-cort.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-reh-duh-cort.pages.dev/"
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes do sistema ou Google Fonts (no máximo 2). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo nas fotos ("Foto de Barbearia Reh duh cort"), contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Reh duh cort
- Tipo: Barbearia
- Endereço: R. Treze de Maio, 187 - Brejaru, Palhoça - SC, 88133-650
- Bairro / cidade: Brejaru / Palhoça - SC
- Telefone: 048996404416
- Link do WhatsApp (usar nos botões): https://wa.me/5548996404416?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (12 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Reh+duh+cort/data=!4m7!3m6!1s0x952735e6780f4d99:0xc05dd6b019aa56c1!8m2!3d-27.6146284!4d-48.6671935!16s%2Fg%2F11ldqd564q!19sChIJmU0PeOY1J5URwVaqGbDWXcA
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–00:00
- quarta-feira: 09:00–00:00
- quinta-feira: 09:00–00:00
- sexta-feira: 09:00–00:00
- sábado: 09:00–00:00
- domingo: 09:00–00:00

### Fotos enviadas (pasta fotos/) — 12 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg
- fotos/08.jpg
- fotos/09.jpg
- fotos/10.jpg
- fotos/11.jpg
- fotos/12.jpg

### AVALIAÇÕES PARA O SITE (2 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Jack E. · 2 anos atrás · ★★★★★
   "Melhor barbearia, profissional excelente em todos os quesitos, a mudança para o melhor é certa depois de cortar com o Reh. 🙏🏼🥇"
2. Guto L. · 2 anos atrás · ★★★★★
   "Atendimento top ,ambiente dentro do padrão sem falar que melhor barbearia da região parabéns!"
