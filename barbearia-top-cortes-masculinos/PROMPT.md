# Tarefa: criar o site de 1 página da Barbearia Top Cortes Masculinos

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Top Cortes Masculinos" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 122 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999288853?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (122) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Top+Cortes+Masculinos/data=!4m7!3m6!1s0x95274a035422bbd3:0xd5325d1d89588990!8m2!3d-27.5957661!4d-48.643727!16s%2Fg%2F11b6s028pr!19sChIJ07siVANKJ5URkIlYiR1dMtU
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Top Cortes Masculinos — Barbearia em Forquilhinhas</title>, e tags Open Graph:
    og:title = "Barbearia Top Cortes Masculinos — Barbearia em Forquilhinhas"
    og:description = "4,9 estrelas no Google com 122 avaliações. Forquilhinhas, São José."
    og:image = "https://barbearia-top-cortes-masculinos.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-top-cortes-masculinos.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Top Cortes Masculinos com letreiro", "Corte degradê feito na Barbearia Top Cortes Masculinos"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Top Cortes Masculinos
- Tipo: Barbearia
- Endereço: R. Ver. Arthur Manoel Mariano, 1530 - Forquilhinhas, São José - SC, 88106-501
- Bairro / cidade: Forquilhinhas / São José - SC
- Telefone: 048999288853
- Link do WhatsApp (usar nos botões): https://wa.me/5548999288853?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (122 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Top+Cortes+Masculinos/data=!4m7!3m6!1s0x95274a035422bbd3:0xd5325d1d89588990!8m2!3d-27.5957661!4d-48.643727!16s%2Fg%2F11b6s028pr!19sChIJ07siVANKJ5URkIlYiR1dMtU
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–19:30
- terça-feira: 09:00–18:00
- quarta-feira: 09:00–19:30
- quinta-feira: 09:00–18:00
- sexta-feira: 09:00–19:30
- sábado: 08:00–15:00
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

### AVALIAÇÕES PARA O SITE (35 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Luiz M. · 3 meses atrás · ★★★★★
   "Ambiente muito bom, bem underground, atendimento top, música de qualidade e profissional de qualidade, pedi negou no meu cabelo de branco e ficou muito bom, recomendo muito!"
2. Dieison S. · um ano atrás · ★★★★★
   "Ambiente agradavel, atendimento e profissionalismo excelentes. O lugar ideal para quem é exigente com os detalhes ou precisa se preparar para um evento importante. Recomendo com certeza e afirmo que vale cada centavo."
3. André S. · um ano atrás · ★★★★★
   "Estou cortando com Diegon pela segunda vezes, voltei por conta do ambiente,troca de ideia,e corte com excelência,deste já sou grato por deixa cabelo na 📐📏 gratidão recomendo."
4. Marcelo S. · 11 meses atrás · ★★★★★
   "Excelente lugar para mudar o visual , um profissional de mão cheia , ambiente organizado e climatizado ,muito top"
5. Dieter O. · um ano atrás · ★★★★★
   "Já corto a mais de 10 anos e com certeza vou continuar. Qualidade e atendimento impecáveis. Diegon é TOP!!!!"
6. Patricia C. · 7 anos atrás · ★★★★★
   "Gostaria de agradecer o ótimo atendimento que eu e meus filhos tivemos na barbearia pelo Diego e pela Lis. Ambiente super despojado, limpo, organizado, agradável
   nos deixando muito a vontade. Com certeza está será a primeira de muitas. Obrigado pelo profissionalismo nota 1000. Patrícia, Nícolas e Isabela."
7. Luciano M. · Editado um ano atrás · ★★★★★
   "Ambiente diferenciado, corte para quem curte originalidade, sem dúvidas a melhor que existe parabéns Diegon é TOP Cortes"
8. Cassiano B. · 6 anos atrás · ★★★★★
   "Cheguei quase na hora do encerramento do expediente, porém o barbeiro foi muito atencioso e cortou o meu cabelo com o maior profissionalismo.
   
   Me deu dicas de corte para ficar melhor de acordo com o formato da minha cabeça.
   
   Ambiente excelente, muito bonito e aconchegante.
   
   Altas barbearia!"
9. Caio S. · um ano atrás · ★★★★★
   "Fui na Barbearia Top Cortes e gostei muito do corte. Atendimento ótimo e ambiente bem agradável. Recomendo!"
10. Carlos F. · 5 anos atrás · ★★★★★
   "Lugar top, ótimo profissional.. dedicado.. atencioso.. corte Top. Vale a pena.  Virei cliente 💪💪💪💪💪"
11. Juliano C. · 2 anos atrás · ★★★★★
   "Recomendo demais ,profissional top,atendimento top,ou seja faz jus ao nome da barbearia,Top cortes ,eu aprovo e recomendo,super dedicado ao corte ."
12. Fábio V. · 7 anos atrás · ★★★★★
   "Lugar descontraído, profissional dedicado, música boa.
   Fantástico, vc que procura auxílio pra cuidar de seu cabelo ou quer ter aquela barba de responsa, eu recomendo a TopCortes."
13. Endrio S. · 7 anos atrás · ★★★★★
   "Ótimo ambiente, profissional super dedicado e talentoso, gostei muito do meu corte, troca altas ideias, gente finissima, valeu !!"
14. Liz M. · um ano atrás · ★★★★★
   "Barbearia diferenciada, boa música, a loja de roupas são muito estilosas e o corte de cabelo é o melhor com certeza."
15. Pedro T. · 8 anos atrás · ★★★★★
   "Melhor que encontrei em São Jose, ótimo atendimento, ambiente bem bom, e o principal, qualidade no trabalho! Vale muito a pena podem acreditar!"
16. Saul G. · Editado 2 anos atrás · ★★★★★
   "Sem dúvida, é  a melhor barbearia da região. Atendimento de excelência, um bom papo e serviço impecável! Nota 10. Recomendo!"
17. Robson L. · 5 anos atrás · ★★★★★
   "Local bem agradável, corte ficou perfeito, estava na busca por uma barbearia em forquilhas de boa qualidade.
   Agora achei recomendo..."
18. Saulo O. · 2 anos atrás · ★★★★★
   "Diegon...cara super atencioso.... profissional e belo papo...local super agradável... RECOMENDO.. Abração Diegon"
19. Carlos M. · Editado 5 anos atrás · ★★★★★
   "Surpreendente! O profissionalismo do Diegon é  admiravel: cordial, competente, caprichoso, conectado com as novas tendências!
   Parabéns, rapaz! Voltarei com certeza!!!"
20. Jonathan C. · 5 anos atrás · ★★★★★
   "Ótimo atendimento, muito profissional virei cliente e tenho total confiança nos cortes e afins..alem de muitas variedades em roupas novas,vale a pena conferir"
21. Robson M. · 3 anos atrás · ★★★★★
   "Profissional competente e caprichoso, atendimento com preocupação aos detalhes, ambiente descontraído e muito estiloso, recomendo!"
22. Valdecir M. · 3 anos atrás · ★★★★★
   "Excelente profissional, forneceu ótimas sugestões de corte e barba, com design muito atual. Top!!!"
23. Luiz J. · 8 anos atrás · ★★★★★
   "É um lugar otimo com um profissional perfeito maravilhoso o trabalho nesse cara ai top."
24. Leandro W. · 7 anos atrás · ★★★★★
   "Preço justo e o trabalho top! Além do atendimento, um lugar descontraido. Vale a pena conferir!"
25. Yury A. · 4 anos atrás · ★★★★★
   "Se está procurando um ótimo corte e uma boa musica encontrou o lugar certo. Recomendo demais !"
26. ELBERT E. · 7 anos atrás · ★★★★★
   "Sou cliente uns anos,  não troco por outro lugar, excelência no que faz, e gente finíssima. O nome faz jus, simplesmente TOP!"
27. Antônio J. · 8 anos atrás · ★★★★★
   "Faz jus ao nome! Serviço excelente, profissional simpático, ambiente descontraído e temático."
28. Tiago C. · 5 anos atrás · ★★★★★
   "Ótimo profissional, ambiente agradável, roupas e material de alta qualidade! Barbearia, piercing, e roupas com muito estilo. Recomendo."
29. Rian R. · 10 anos atrás · ★★★★★
   "Melhor corte. Se mudou pra longe da minha casa e mesmo assim continuei frequentando pela qualidade"
30. Regivelton A. · 7 anos atrás · ★★★★★
   "Tá de parabéns, recebe muito bem as pessoas e é um baita profissional 👏👏
   Recomendo 👏👏"
