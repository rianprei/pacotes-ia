# Tarefa: criar o site de 1 página da SpaceCuts Barbearia

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "SpaceCuts Barbearia" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 159 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991342733?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (159) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/SpaceCuts+Barbearia/data=!4m7!3m6!1s0x952735f5bc2c8541:0x6002e917a56ac8af!8m2!3d-27.6352784!4d-48.688747!16s%2Fg%2F11x8_5ml5q!19sChIJQYUsvPU1J5URr8hqpRfpAmA
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>SpaceCuts Barbearia — Barbearia em Pedra Branca</title>, e tags Open Graph:
    og:title = "SpaceCuts Barbearia — Barbearia em Pedra Branca"
    og:description = "5,0 estrelas no Google com 159 avaliações. Pedra Branca, Palhoça."
    og:image = "https://spacecuts-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://spacecuts-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da SpaceCuts Barbearia com letreiro", "Corte degradê feito na SpaceCuts Barbearia"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: SpaceCuts Barbearia
- Tipo: Barbearia
- Endereço: R. Recanto dos Santos, 71 - Pedra Branca, Palhoça - SC, 88132-218
- Bairro / cidade: Pedra Branca / Palhoça - SC
- Telefone: 048991342733
- Link do WhatsApp (usar nos botões): https://wa.me/5548991342733?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (159 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/SpaceCuts+Barbearia/data=!4m7!3m6!1s0x952735f5bc2c8541:0x6002e917a56ac8af!8m2!3d-27.6352784!4d-48.688747!16s%2Fg%2F11x8_5ml5q!19sChIJQYUsvPU1J5URr8hqpRfpAmA
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 10:00–21:00
- terça-feira: 10:00–21:00
- quarta-feira: 10:00–21:00
- quinta-feira: 10:00–21:00
- sexta-feira: 10:00–21:00
- sábado: 09:00–18:00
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

### AVALIAÇÕES PARA O SITE (59 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Dhiovana C. · 2 meses atrás · ★★★★★
   "Uma barbearia diferenciada, meu marido gosta muitooo, nós moramos na serra e nos organizamos  pra vim na palhoça para ele ser atendido pelo Amorim. Eu gosto de vim com ele, gosto do ambiente, acho interessante a forma como eles combinam autenticidade e excelência. Indico muito esse lugar."
2. Hernani C. · Editado 5 meses atrás · ★★★★★
   "Equipe sensacional! Os barbeiros são muito habilidosos, recepcionista muito gente fina e o café excelente!"
3. Hernani C. · 5 meses atrás · ★★★★★
   "Melhor barbearia da Grande Florianópolis!
   Equipe fera! Cerveja gelada e ambiente muito massa!"
4. Airton K. · 5 meses atrás · ★★★★★
   "Melhor barbearia! Atendimento excelente e ambiente muito organizado! Todos estão de parabéns"
5. Filipe M. · 4 meses atrás · ★★★★★
   "Sem dúvidas, a melhor barbearia da Grande Florianópolis! Atendimento impecável. O Juninho é um profissional diferenciado, extremamente competente e detalhista, resultado sempre acima das expectativas. Recomendo de olhos fechados!"
6. Gabriela S. · 5 meses atrás · ★★★★★
   "Tenho um filho autista de 11 anos, nível 2 de suporte, com sensibilidades ao toque, mas ele sempre foi tão acolhido pelos profissionais, que temos horário fixo todas as quartas, e ele sempre fica com seu cabelinho impecável. As mães atípicas, indico demais essa barbearia que tem nosso coracao ❤️"
7. Thiago S. · 4 meses atrás · ★★★★★
   "Eu confio no trabalho deles, faço cabelo e barba com o Amorim, já fazem alguns anos e eu não troco por nada. Atualmente moro na Serra, mas mesmo assim não deixo de ir fazer meu atendimento todo mês.
   Atendimento excelente, ambiente agradável, e um ótimo trabalho.
   
   Super indico o trabalho deles."
8. Pablo J. · 4 meses atrás · ★★★★★
   "Super recomendo, barbearia com ótimos profissionais e ambiente diferenciado com um café top."
9. Renato R. · Editado 5 meses atrás · ★★★★★
   "Demorei um tempo para encontrar uma barbearia que eu curtisse o corte de cabelo e barba, barbeiro Amorim excelente, atendimento fora da curva!"
10. William · 4 meses atrás · ★★★★★
   "Excelente atendimento, ambiente agradável e corte impecável. Gabriel sempre muito atencioso. Recomendo"
11. Rafael L. · 5 meses atrás · ★★★★★
   "Excelente atendimento e ambiente muito agradável. Os caras são profissionais, capricham no corte e fazem a gente se sentir à vontade. Dá pra ver o cuidado com cada cliente. Recomendo de olhos fechados!"
12. Daiana S. · 3 meses atrás · ★★★★★
   "Acompanhei meu noivo na barbearia. Lugar estiloso, recepcionista nota dez. Atendimento especializado. Ambiente muito confortável.
   Trabalho do atendente excelente, a barba ficou excelente!"
13. Mauro B. · 3 meses atrás · ★★★★★
   "Excelente atendimento, ambiente bacana e muito profissionalismo. O corte e a barba ficaram ótimos. Gabriel excelente barbeiro."
14. Gabriel I. · 5 meses atrás · ★★★★★
   "Atendimento excepcional! Cliente a 5 anos e não troco. Todos os barbeiros tem um nível excelente de trabalho! Gurizada é boa mesmo!"
15. Flavio P. · 3 meses atrás · ★★★★★
   "Foi minha primeira vez em uma barbearia! Experiência muito legal. Ambiente muito receptivo. Atendimento nota dez."
16. Mayron M. · 5 meses atrás · ★★★★★
   "Trabalho impecável! O Juninho manda muito bem, corte perfeito, atendimento excelente e muito capricho. Recomendo demais!"
17. Tayslan O. · 2 meses atrás · ★★★★★
   "Excelente atendimento com aquele cafezinho já de entrada, corte de cabelo excepcional."
18. Felipe M. · 4 meses atrás · ★★★★★
   "Melhor barbearia da região! Já corto há 13 anos com o Amorim, atendimento impecável.
   
   Recomendo fortemente"
19. Matheus C. · 5 meses atrás · ★★★★★
   "Barbearia nota 10! Ambiente ótimo e profissionais muito capacitados e atenciosos. Tenho o plano mensal e vale muito a pena… Recomendo!"
20. Oliver E. · 9 meses atrás · ★★★★★
   "Um ótimo ambiente, com uma equipe de profissionais de excelência, já sou cliente a muito tempo. Indico com certeza"
21. Artus A. · um ano atrás · ★★★★★
   "Local excelente, muito confortável, música ambiente muito relaxante. Quantos aos profissionais, atuam com excelência, se notando isso nos cuidados com os detalhes. Fortemente recomendo para quem procura um local que se preocupa com o corte e a aparência do cliente!"
22. Paulo M. · 4 meses atrás · ★★★★★
   "Melhor barbearia de Palhoça, corto com o Juninho a mais de 7 anos. E falando do lugar também é muito top."
23. Cristyan F. · um ano atrás · ★★★★★
   "Ótima barbearia,  ambiente aconchegante e otimos profissionais! Sou atendido pelo barbeiro Amorim, que é um profissional muito atencioso e dedicado."
24. Alice L. · Editado 3 meses atrás · ★★★★★
   "Maravilhosa, ótimo atendimento.
   Menino chamado Gabriel me atendeu muito bem, superou minhas expectativas."
25. Bernardo M. · 5 meses atrás · ★★★★★
   "Qualidade nos serviços, produtos e atendimento de primeira. Além de terem planos com os melhores custo-benefício para o cliente. 👏👏👏"
26. Geraldo S. · 5 meses atrás · ★★★★★
   "A Space Cuts é uma excelente barbearia. Um ótimo atendimento, um ambiente top e excelentes profissionais."
27. Pedro V. · 4 meses atrás · ★★★★★
   "Corte perfeito, estabelecimento ótimo! Funcionários muito gentis, bom preço super recomendo."
28. New C. · 9 meses atrás · ★★★★★
   "Frequento a barbearia há cerca de 3 anos e o atendimento continua impecável! A equipe é super profissional, atenciosa e realmente escuta o que o cliente quer. O ambiente é organizado, limpo e muito agradável. Sempre saio exatamente com o corte que imaginei — dá pra ver que eles se preocupam com cada detalhe. Virei cliente fiel e recomendo"
29. Fábio M. · Editado 3 meses atrás · ★★★★★
   "Pessoal é sensacional. Ambiente muito bacana, atendimento excelente, aquele cafezinho e o serviço de primeira. Recomendo sempre!!!"
30. Leandro C. · 9 meses atrás · ★★★★★
   "O ambiente é muito bacana e o atendimento é impecável. Sou atendido semanalmente pelo barbeiro Gabriel, e ele manda bem demais. Recomendo muito!"
