# Tarefa: criar o site de 1 página da Troia Barbearia

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Troia Barbearia" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 49 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996560148?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (49) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Troia+Barbearia/data=!4m7!3m6!1s0x95273566172eb0ed:0x9c1fc978b60d5c12!8m2!3d-27.6361145!4d-48.6722414!16s%2Fg%2F11s9yvf2ts!19sChIJ7bAuF2Y1J5URElwNtnjJH5w
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Troia Barbearia — Barbearia em Passa Vinte</title>, e tags Open Graph:
    og:title = "Troia Barbearia — Barbearia em Passa Vinte"
    og:description = "5,0 estrelas no Google com 49 avaliações. Passa Vinte, Palhoça."
    og:image = "https://troia-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://troia-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Troia Barbearia com letreiro", "Corte degradê feito na Troia Barbearia"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Troia Barbearia
- Tipo: Barbearia
- Endereço: Rua : Prefeito Reinoldo Alves, 1086 - Passa Vinte, Palhoça - SC, 88133-150
- Bairro / cidade: Passa Vinte / Palhoça - SC
- Telefone: 048996560148
- Link do WhatsApp (usar nos botões): https://wa.me/5548996560148?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (49 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Troia+Barbearia/data=!4m7!3m6!1s0x95273566172eb0ed:0x9c1fc978b60d5c12!8m2!3d-27.6361145!4d-48.6722414!16s%2Fg%2F11s9yvf2ts!19sChIJ7bAuF2Y1J5URElwNtnjJH5w
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 07:00–19:00
- terça-feira: 07:00–19:00
- quarta-feira: 07:00–19:00
- quinta-feira: 07:00–19:00
- sexta-feira: 07:00–19:00
- sábado: 07:00–19:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 7 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg

### AVALIAÇÕES PARA O SITE (16 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Deivid M. · 3 anos atrás · ★★★★★
   "Perfeito!
   
   Atendimento excelente e profissional qualificado.
   
   Com certeza se você procura um lugar bacana e com qualidade, aqui é o lugar certo..."
2. José G. · 3 anos atrás · ★★★★★
   "Atendimento diferenciado, excelente profissional e o ambiente muito bom, ótimo e fácil de chegar."
3. Salomão M. · 3 anos atrás · ★★★★★
   "Ótimo atendimento, ótimo profissional, muitas risadas e papo cabeça, super recomendo. Virei ator de Hollywood 😁"
4. Murilo B. · 4 anos atrás · ★★★★★
   "Meus parabéns, além de um excelente trabalho, um atendimento de forma muito educado!
   Desejo muito sucesso!
   Ganhou um cliente!"
5. Beto L. · 4 anos atrás · ★★★★★
   "Melhor  da região.. super recomendo, tanto o atendimento quanto ao serviço de primeira.. Parabéns 👏👏👏👏"
6. PAULO G. · 4 anos atrás · ★★★★★
   "Excelente atendimento Vip, parabéns pelo ambiente, recepção e atendimento profissional diferenciado"
7. Pétrus L. · 4 anos atrás · ★★★★★
   "Brabo  de mais!!!! Atendimento  ótimo o barbeiro  Ramon  muito  gente boa  e nem se fala o corte ficou muito bom índico de mais"
8. Lorenzo W. · 3 anos atrás · ★★★★★
   "Simplesmente a melhor barbearia.
   O atendimento é atencioso, o serviço de corte de cabelo é extremamente profissional e o ambiente é muito confortável."
9. COMERCIAL C. · 3 anos atrás · ★★★★★
   "Ótimo atendimento, muito detalhista e cuidadoso.  Preço muito bom, vale muito a pena conhecer."
10. Sidney S. · 4 anos atrás · ★★★★★
   "Melhor Barbearia da Região, com um ambiente moderno, tudo limpinho e um excelente atendimento, estão de parabéns. super recomendo 👏👏👏👏👏"
11. Elisson C. · 4 anos atrás · ★★★★★
   "Local limpone arejado, preço honesto, profissionais capacitados e ótimo atendimento. Satisfeito."
12. Ramon R. · Editado 4 anos atrás · ★★★★★
   "NOSSO PRINCIPAL OBJETIVO  ALÉM DO CORTE PERSONALIZADO UM ATENDIMENTO COM BOAS RISADAS E ASSUNTO PRODUTIVO 🚀"
13. Teylor P. · 4 anos atrás · ★★★★★
   "Corte e atendimento de muita qualidade, barbeiro Ramon muito atencioso e perfeccionista em todos os detalhes."
14. Rilion S. · 4 anos atrás · ★★★★★
   "Profissional de alto conhecimento sem contar do atendimento diferenciado,  equipamentos de ponta com cereza irei voltar."
15. George N. · 4 anos atrás · ★★★★★
   "Excelente barbearia! Ótimo profissional!
   Local agradável e muito bem organizado."
16. JUNIO G. · 3 anos atrás · ★★★★★
   "Serviço de qualidade, técnica para vários tipos de corte, bom papo, Recomendo 👏🏽👏🏽👏🏽👏🏽👏🏽"
