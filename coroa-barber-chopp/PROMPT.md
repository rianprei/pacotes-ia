# Tarefa: criar o site de 1 página da Coroa Barber & Chopp

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Coroa Barber & Chopp" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 60 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991645473?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (60) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Coroa+Barber+%26+Chopp/data=!4m7!3m6!1s0x952749b9573b6c91:0x7c88b6acef343c92!8m2!3d-27.5588124!4d-48.6308791!16s%2Fg%2F11z4r_8k87!19sChIJkWw7V7lJJ5URkjw076y2iHw
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Coroa Barber & Chopp — Barbearia em Areias</title>, e tags Open Graph:
    og:title = "Coroa Barber & Chopp — Barbearia em Areias"
    og:description = "4,9 estrelas no Google com 60 avaliações. Areias, São José."
    og:image = "https://coroa-barber-chopp.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://coroa-barber-chopp.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Coroa Barber & Chopp com letreiro", "Corte degradê feito na Coroa Barber & Chopp"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Coroa Barber & Chopp
- Tipo: Barbearia
- Endereço: R. Francisco Jacinto de Melo, 1620 - Sl 01 - Areias, São José - SC, 88113-300
- Bairro / cidade: Areias / São José - SC
- Telefone: 048991645473
- Link do WhatsApp (usar nos botões): https://wa.me/5548991645473?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (60 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Coroa+Barber+%26+Chopp/data=!4m7!3m6!1s0x952749b9573b6c91:0x7c88b6acef343c92!8m2!3d-27.5588124!4d-48.6308791!16s%2Fg%2F11z4r_8k87!19sChIJkWw7V7lJJ5URkjw076y2iHw
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–21:00
- terça-feira: 09:00–21:00
- quarta-feira: 09:00–21:00
- quinta-feira: 09:00–21:00
- sexta-feira: 09:00–21:00
- sábado: 09:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 3 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg

### AVALIAÇÕES PARA O SITE (17 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Eliano D. · 5 meses atrás · ★★★★★
   "Melhor lugar, fez minha barba certinha com qualidade discutimos produtos me orientou  no que usar sem contar o carinho e o ambiente maravilhoso"
2. Anny G. · 2 semanas atrás · ★★★★★
   "Ambiente maravilhoso, atendimento excelente, e o serviço tipo, barbeiro George 👏"
3. Rafael A. · 2 semanas atrás · ★★★★★
   "Atendimento excelente, ambiente bem limpo e organizado, equipamento novinho e café de primeira. Ganharam um freguês com certeza. Cortei e fiz a barba com o Lucas, cara super gente fina"
4. Wyll D. · 3 semanas atrás · ★★★★★
   "Serviço excelente, ambiente espetacular, uma experiência fora do comum para quem quer deseja um corte de cabelo ou um barbear rente e preciso.
   Ambiente familiar e aconchegante."
5. Augusto S. · 3 semanas atrás · ★★★★★
   "Excelente! Serviço impecável! ótimos profissionais, atendimento, chopp, local, tudo de alto nível, recomendo muito!"
6. Carlos A. · 5 meses atrás · ★★★★★
   "Excelente atendimento! Excelente profissional! Sabe ouvir o cliente. Ambiente limpo e aconchegante. Deu boas dicas. Eu o recomendo!"
7. Mario F. · 5 meses atrás · ★★★★★
   "Melhor profissional da região sem dúvida alguma.
   Indico de olhos fechados.
   Atendimento da barbearia é TOP!"
8. Rodrigo G. · Editado 5 meses atrás · ★★★★★
   "Excelente Serviço. Barbearia top. Galera manda muito bem. Super recomendo, baita localização 👏🏻👏🏻👏🏻"
9. Oldemar G. · 5 meses atrás · ★★★★★
   "Experiência excelente.
   Bem localizado, ambiente agradável e profissionalismo nota 10."
10. IVONIR M. · 5 meses atrás · ★★★★★
   "Muito profissional, barbeiro educado , ambiente confortável e bem limpo , recepcionista muito receptiva"
11. Vinicius K. · 5 meses atrás · ★★★★★
   "A melhor barbearia que tem na região, onde você tem uma resenha com um chopp gelado.
   Excelente atendimento, preço justo, entrega de qualidade."
12. Marcos S. · 5 meses atrás · ★★★★★
   "Espaço fantástico,profissional incrível,ambiente sofisticado,chopp gelado
   Super recomendado"
13. Alexandre V. · 6 meses atrás · ★★★★★
   "Profissional de primeira. O corte de cabelo com ele fica perfeito. Já cortava com ele em outra barbearia e agora neste local. A barbearia está muito linda. Tudo novo e muito organizado. Além de poder degustar um chopp se quiser. 😁"
14. Priscila C. · 6 meses atrás · ★★★★★
   "Excelente atendimento!
   Barbeiros altamente qualificados!
   Atendimento com criança nota 1000!"
15. Elton C. · 6 meses atrás · ★★★★★
   "Barbearia de alto padrão, com profissionais excelentes e um lugar ótimo até para quem aguarda ser atendido!"
16. Marina P. · 6 meses atrás · ★★★★★
   "Minha experiência com o coroa é sempre maravilhosa, o corte e o atendimento sempre perfeito. Tem a mão leve conversa agradável e o ambiente nem se fala lindo."
17. Diego G. · 6 meses atrás · ★★★★★
   "Excelente atendimento e ambiente, com certeza é uma das melhores barbearias de areias!"
