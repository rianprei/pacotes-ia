# Tarefa: criar o site de 1 página da Barbearia Morche - Biguaçu - Sua barbearia por assinatura

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Morche - Biguaçu - Sua barbearia por assinatura" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 158 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991315794?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (158) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Morche+-+Bigua%C3%A7u+-+Sua+barbearia+por+assinatura/data=!4m7!3m6!1s0x95274d7e691b20fb:0x935ecc3048b62409!8m2!3d-27.5071594!4d-48.6524188!16s%2Fg%2F11sc747vhz!19sChIJ-yAbaX5NJ5URCSS2SDDMXpM
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Morche - Biguaçu - Sua barbearia por assinatura — Barbearia em Rio Caveiras</title>, e tags Open Graph:
    og:title = "Barbearia Morche - Biguaçu - Sua barbearia por assinatura — Barbearia em Rio Caveiras"
    og:description = "5,0 estrelas no Google com 158 avaliações. Rio Caveiras, Biguaçu."
    og:image = "https://barbearia-morche-biguacu-sua-barbearia-p.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-morche-biguacu-sua-barbearia-p.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Morche - Biguaçu - Sua barbearia por assinatura com letreiro", "Corte degradê feito na Barbearia Morche - Biguaçu - Sua barbearia por assinatura"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Morche - Biguaçu - Sua barbearia por assinatura
- Tipo: Barbearia
- Endereço: R. Davi Francisco Prazeres, 35 - Rio Caveiras, Biguaçu - SC, 88161-724
- Bairro / cidade: Rio Caveiras / Biguaçu - SC
- Telefone: 048991315794
- Link do WhatsApp (usar nos botões): https://wa.me/5548991315794?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (158 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Morche+-+Bigua%C3%A7u+-+Sua+barbearia+por+assinatura/data=!4m7!3m6!1s0x95274d7e691b20fb:0x935ecc3048b62409!8m2!3d-27.5071594!4d-48.6524188!16s%2Fg%2F11sc747vhz!19sChIJ-yAbaX5NJ5URCSS2SDDMXpM
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 12:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–13:00
- domingo: Fechado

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

### AVALIAÇÕES PARA O SITE (31 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Juliana M. · 3 meses atrás · ★★★★★
   "A melhor barbearia de Biguaçu! Equipe atenciosa. Ambiente agradável, limpo e organizado. Os melhores 💎"
2. Cristiano S. · 3 meses atrás · ★★★★★
   "Profissionais  de alta qualidade, ambiente nota 10, podem ir sem medo e terá a melhor experiência"
3. Evelyn R. · 3 meses atrás · ★★★★★
   "Meu pai teve um atendimento com o profissional Thiago e gostou muito da experiência, muito atencioso e simpático."
4. Raquel S. · 9 meses atrás · ★★★★★
   "Corto com eles há quase 3 anos e o trabalho é impecável sempre. O corte é top demais e o atendimento excelente. A Manu, o Thiago e a Ju são muito profissionais, atenciosos e caprichosos. Recomendo muito!"
5. Bruna V. · 9 meses atrás · ★★★★★
   "Palavras do meu filho.
   São muito legais
   São muito rápidos e fazem um trabalho bem bonito. Cliente Davih 💕
   Realmente são muito atenciosos , gentis , de um profissionalismo sem igual na nossa região..
   Obrigada por tanto carinho e cuidado com meus filhos
   Junior e Davih"
6. Rafael D. · Editado 10 meses atrás · ★★★★★
   "Já sou cliente a mais de 3 anos! Profissionais capacitados, atenciosos,  dedicados em sempre entregar o melhor! Sempre quando viajo fico desesperado em ter que cortar meu cabelo com outra pessoa. Melhor lugar pra cuidar do seu visual!"
7. Isabela S. · um ano atrás · ★★★★★
   "Sou sempre muito bem atendida na Barbearia Morche. Corto o cabelo com a profissional Manuela a tempo e a mesma é extremamente atenciosa, simpática e tem muita habilidade. Resultado sempre top! Dá pra perceber o cuidado e o carinho em cada detalhe. Com certeza voltarei e recomendo!"
8. Thiago M. · um ano atrás · ★★★★★
   "Corto o cabelo nessa barbearia há mais de 2 anos e continuo voltando porque o atendimento é excelente, os cortes são sempre no capricho e o ambiente é top demais! Lugar agradável, com profissionais que realmente sabem o que estão fazendo. Recomendo de olhos fechados."
9. Camila R. · 9 meses atrás · ★★★★★
   "Ambiente impecável, profissionais de alta qualidade, eu amo o trabalho deles e não troco por nada ❤️🤌🏼"
10. Maicon C. · 10 meses atrás · ★★★★★
   "Excelente atendimento, ambiente acolhedor, profissionais capacitados, educados e sabem o que fazem. Recomendo o a trabalho da barbearia com toda certeza."
11. Heric K. · 10 meses atrás · ★★★★★
   "A barbearia é top!! O corte foi rápido e o profissional é muito habilidoso! Sai de lá com a sensação de um corte impecável e um atendimento de primeira! Recomendo demais!!!"
12. Gui C. · 10 meses atrás · ★★★★★
   "Profissionais excelentes, fazem o trabalho da melhor forma, th deixou na regua maxima🙅🏼‍♂️🙅🏼‍♂️"
13. Cris A. · 8 meses atrás · ★★★★★
   "Atendimento excelente, não troco por nada. Bem organizado e atendimento perfeito do começo ao fim 💙"
14. Ana R. · 9 meses atrás · ★★★★★
   "Melhor barbearia de biguaçu, profissionais experientes e cuidadosos. Super indico 💈💇🏻‍♂️"
15. Juliana · Editado 3 meses atrás · ★★★★★
   "A melhor Barbearia de Biguaçu! Equipe atenciosa, ambiente agradável, limpo e organizado. Os melhores 💙"
16. João H. · Editado 9 meses atrás · ★★★★★
   "Corte 100%, valor justo e atendimento excelente de todos os colaboradores, não teria lugar melhor para indicar!"
17. Julia S. · um ano atrás · ★★★★★
   "Excelentes com crianças, meu filho tem 2 anos e não havia se adaptado a nenhuma barbearia anteriormente. Sempre muito gentis."
18. Guilherme S. · um ano atrás · ★★★★★
   "Excelentes profissionais.
   Barbearia limpinha, ambiente contagiante e ótimo atendimento. Recomendo 100%"
19. Anderson G. · um ano atrás · ★★★★★
   "Incrível, a melhor barbearia, sem dúvida, são incríveis, eu e meus filhos só cortamos lá"
20. Vi T. · 9 meses atrás · ★★★★★
   "MELHOR DOS MELHORES!!! Pensava que não havia não havia outras formas de milagres, mas acreditem eles conseguem!!!!!!"
21. Rafael P. · 9 meses atrás · ★★★★★
   "Ambiente muito agradável, atendimento diferenciado e muita qualidade nos serviços prestados"
22. Stéphany L. · um ano atrás · ★★★★★
   "alto padrão de qualidade! corte sempre certo e recepção lá em cima! a melhor, com certeza!"
23. Juliana M. · 4 anos atrás · ★★★★★
   "A Manu é uma excelente profissional! Caprichosa, talentosa e ágil! Sem contar o atendimento incrível e acolhedor, ah e uma barbearia toda planejada e linda! Melhor barbeira de Biguaçu 🔥"
24. Fabriciano J. · 2 anos atrás · ★★★★★
   "Essa é sem sombra de dúvidas,a melhor barbearia de Biguaçu,se você procura qualidade de serviço, atendimento diferenciado,conforto,o lugar é aqui,vem pra "família morche"!"
25. Jéssica F. · 3 anos atrás · ★★★★★
   "A Manu e excelente meu filho até pede para corta o cabelo agora kkk além de ser uma profissional maravilhosa faz degradê em criança 🤩❤️"
26. Josu G. · 3 anos atrás · ★★★★★
   "Simplesmente a manu e o Gabi são ótimos profissionais. Gente boa fazem seu trabalho muito bem super recomendo"
27. Nathállia D. · um ano atrás · ★★★★★
   "Os melhores que temos!!! Profissionais queridos, qualificados e dominam o que fazem como ninguém ✨"
28. Arthur C. · 2 anos atrás · ★★★★★
   "A Manu é braba, barbearia sempre organizada e limpa, sem contar que ela e uma querida e corta bem pra caramba!"
29. João W. · Editado um ano atrás · ★★★★★
   "Melhor barbearia da região, sempre um prazer ficar na reguá com a melhor barbeira mundo!"
30. Mário C. · Editado 10 meses atrás · ★★★★★
   "Do corte mais tradicional ao mais moderno, a melhor que temos! Há 6 anos seguindo, cortando com ela e não troco!"
