# Tarefa: criar o site de 1 página da Barbearia Memphis - Kobrasol - São José

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Memphis - Kobrasol - São José" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 291 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991781798?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (291) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Memphis+-+Kobrasol+-+S%C3%A3o+Jos%C3%A9/data=!4m7!3m6!1s0x952737510fb3f1e7:0xcd74c7f90797c2ab!8m2!3d-27.5987811!4d-48.6141371!16s%2Fg%2F11fm19yskd!19sChIJ5_GzD1E3J5URq8KXB_nHdM0
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Memphis - Kobrasol - São José — Barbearia em Kobrasol</title>, e tags Open Graph:
    og:title = "Barbearia Memphis - Kobrasol - São José — Barbearia em Kobrasol"
    og:description = "4,9 estrelas no Google com 291 avaliações. Kobrasol, São José."
    og:image = "https://barbearia-memphis-kobrasol-sao-jose.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-memphis-kobrasol-sao-jose.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Memphis - Kobrasol - São José com letreiro", "Corte degradê feito na Barbearia Memphis - Kobrasol - São José"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Memphis - Kobrasol - São José
- Tipo: Barbearia
- Endereço: R. Emerson Ferrari, 345 - Sl 4 - Kobrasol, São José - SC, 88102-060
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048991781798
- Link do WhatsApp (usar nos botões): https://wa.me/5548991781798?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (291 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Memphis+-+Kobrasol+-+S%C3%A3o+Jos%C3%A9/data=!4m7!3m6!1s0x952737510fb3f1e7:0xcd74c7f90797c2ab!8m2!3d-27.5987811!4d-48.6141371!16s%2Fg%2F11fm19yskd!19sChIJ5_GzD1E3J5URq8KXB_nHdM0
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 10:00–20:00
- terça-feira: 10:00–20:00
- quarta-feira: 10:00–20:00
- quinta-feira: 10:00–20:00
- sexta-feira: 10:00–20:00
- sábado: 09:00–17:00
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

### AVALIAÇÕES PARA O SITE (84 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Ricardo O. · uma semana atrás · ★★★★★
   "Melhor barbearia da cidade! Pessoal educado, ambiente muito agradável e preço justo. Indico para todos."
2. Wendel L. · um mês atrás · ★★★★★
   "Excelente barbearia, fui a primeira vez aí e já gostei, galera gente boa, atendimento top, e quem cortou meu cabelo foi o Zan, excelente profissional, top demais!!"
3. Cácio N. · um mês atrás · ★★★★★
   "Excelentes profissionais, uma ótima estrutura e ainda conta com tatuador. Muito bem localizada, fica praticamente na Central do Kobrasol. Recomendo."
4. Lucca E. · um mês atrás · ★★★★★
   "Ótimo atendimento, já corto com eles a 3 anos e  foi uma das minha melhores escolhas"
5. Débora F. · uma semana atrás · ★★★★★
   "Melhor barbearia para cortar cabelo de criança, todos eles são muito atenciosos e pacientes."
6. Dii A. · 4 meses atrás · ★★★★★
   "Estive aí recentemente e fiz a minha sobrancelha com a Pérola, Um atendimento incrível, amei o trabalho dela, uma profissional ótima, parabéns ❤️🙏🏻🙏🏻"
7. Humberto S. · 7 meses atrás · ★★★★★
   "Excelente local para cortar o cabelo.
   Ótimo ambiente. Ótimo tratamento.
   Com agendamento antecipado para cortes.
   Chama o Luís e faça um ótimo corte."
8. Daniel W. · 4 meses atrás · ★★★★★
   "Muito bom!!! Recomendo demais. Entrei parecendo o Chitãozinho e saí galã de novela 😎"
9. Denis R. · 3 meses atrás · ★★★★★
   "Ótimo atendimento e profissional excelente. Cortei com Marlon.
   Profissional nota 10"
10. Jean S. · 4 meses atrás · ★★★★★
   "Muito boa, meus filhos adoraram o atendimento e eu gostei muito do corte de cabelo."
11. Gustavo S. · 4 meses atrás · ★★★★★
   "Fui parar por acaso ali, e muito bom o corte! Acertaram de primeira, virei cliente e recomendo muito a barbearia."
12. Heron M. · 5 meses atrás · ★★★★★
   "Sempre muito legal, o Enrique é um ótimo profissional e sempre deixa do jeito que pedimos..."
13. Guilherme S. · 7 meses atrás · ★★★★★
   "Sem dúvidas uma das melhores. Sempre que vou pra região a trabalho ou passeio, passo lá pra cuidar da barba.
   Atendimento, ambiente, preço, detalhes, cuidado, tudo com nota máxima! Recomendo fortemente."
14. Ismael P. · 5 meses atrás · ★★★★★
   "Ótimo ambiente, os guris são super atencioso, e o corte e top, estão de parabéns"
15. Paulo S. · 6 meses atrás · ★★★★★
   "Sempre muito bem atendido pelo Luís e seus colaboradores atendimento excepcional tanto quanto a qualidade do serviço prestado"
16. Marco · 7 meses atrás · ★★★★★
   "Conheci a barbearia por recomendação. Desde então já se foram uns 4 anos. Sempre cortei com o Luís, profissional excepcional. Além de ser muito gente boa tem muito bom gosto musical. Sonzeira de primeira e ótimo ambiente."
17. Gabriel S. · 7 meses atrás · ★★★★★
   "Excelente atendimento e serviço de alta qualidade. Ambiente organizado, profissionais atenciosos e corte sempre no padrão. Recomendo!"
18. JEFFERSON S. · 7 meses atrás · ★★★★★
   "Ja corto meu cabelo e faço minha barba a bastante tempo com o Luiz e os meninos. Clima top, atendimento sensacional e deixa o serviço do jeito que pedimos. Recomendo para cliente que procuram exclusividade. Tenho 42 anos, vendedor e estar alinhado e ser bem atendido sao valores que nao negócio. Aproveito e agradeço ao Luiz e ao staff da Memphis pelo bom trabalho."
19. Pablo O. · 4 meses atrás · ★★★★★
   "Corte excepcional, barbeiros mt carismáticos, e pela qualidade do lugar e da experiência, o corte foi incrivelmente barato"
20. Adriana S. · 7 meses atrás · ★★★★★
   "Excelente atendimento! Corto o cabelo com o Luiz a muitos anos! Impecável o atendimento, e a música que fica tocando no fundo! Ambiente gostoso!"
21. Maico L. · 7 meses atrás · ★★★★★
   "Muito boa experiência, nota 10 no atendimento! Equipe atenciosa, cerveja gelada e um corte de respeito. Recomendo"
22. Andreia D. · 7 meses atrás · ★★★★★
   "Espaço muito show. Limpo, organizado. Frequentamos desde 2021 e somos apaixonados! Excelentes profissionais. Sempre uma boa resenha! Top Top Top"
23. Rodrigo S. · 7 meses atrás · ★★★★★
   "Bem localizado, ambiente super agradável, Luis muito profissional sempre me deu uma ótima atenção.
   Recomendo!"
24. Rafa N. · 7 meses atrás · ★★★★★
   "Já fui em várias barbearias, mas a Memphis realmente se destaca. Atendimento top, ambiente muito bom e o corte sempre fica exatamente como eu quero. Dá pra ver que eles têm cuidado com cada detalhe. Virei cliente!"
25. Daniel S. · 7 meses atrás · ★★★★★
   "Excelente atendimento!
   Frequento a mais de 3 anos, sempre atendido muito bem !
   Obrigado a todos !"
26. Thiago H. · 7 meses atrás · ★★★★★
   "Otimo ambiente.
   Profissionais qualificados com alto nivel de treinamento e profissionalismo, atendido sempre no horario marcado."
27. Yukio S. · 7 meses atrás · ★★★★★
   "Atendimento excepcional,  cortes de cabelos modernos,  sala de esperas com cafés e bolachas.
   Já sou cliente há muito tempo."
28. Felipe G. · 7 meses atrás · ★★★★★
   "Parabéns pelo trabalho Luís! Serviço sempre impecável, ambiente muito bom e sempre muito limpo!"
29. Robson S. · 10 meses atrás · ★★★★★
   "Tratamento top, bem localizado com climatização interna, acomodações bem confortáveis, colaboradores sempre com educação e respeito. Serviços prestados com habilidade e perícia. Recomendo muito essa rapaziada."
30. Gerson B. · um ano atrás · ★★★★★
   "Sempre corto o cabelo ali, ambiente muito legal, tem uma TV onde toca clipes de música, rock bom, tem cafézinho, sofás, lugar para sentar, banheiros, uma lojinha de doces, etc. Além do atendimento ser de primeira! 5 estrelas."
