# Tarefa: criar o site de 1 página da SOCIALITE Premium Salon

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "SOCIALITE Premium Salon" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 94 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996805669?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (94) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/SOCIALITE+Premium+Salon/data=!4m7!3m6!1s0x9527362f56f0fb9b:0xbfefb7118afedf1d!8m2!3d-27.5958951!4d-48.6148399!16s%2Fg%2F11c48f3yc4!19sChIJm_vwVi82J5URHd_-ihG3778
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>SOCIALITE Premium Salon — Salão de beleza em Kobrasol</title>, e tags Open Graph:
    og:title = "SOCIALITE Premium Salon — Salão de beleza em Kobrasol"
    og:description = "5,0 estrelas no Google com 94 avaliações. Kobrasol, São José."
    og:image = "https://socialite-premium-salon.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://socialite-premium-salon.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da SOCIALITE Premium Salon com letreiro", "Corte degradê feito na SOCIALITE Premium Salon"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: SOCIALITE Premium Salon
- Tipo: Salão de beleza
- Endereço: Vancouver Residencial - R. Antônio Scherer, 737 - Lj 5 - Kobrasol, São José - SC, 88102-090
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048996805669
- Link do WhatsApp (usar nos botões): https://wa.me/5548996805669?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (94 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/SOCIALITE+Premium+Salon/data=!4m7!3m6!1s0x9527362f56f0fb9b:0xbfefb7118afedf1d!8m2!3d-27.5958951!4d-48.6148399!16s%2Fg%2F11c48f3yc4!19sChIJm_vwVi82J5URHd_-ihG3778
- Instagram: não tem (não mostrar)
- Serviços listados no Google: Outros horários

### Horários (segunda a domingo)
- segunda-feira: sem informação no Google
- terça-feira: sem informação no Google
- quarta-feira: sem informação no Google
- quinta-feira: sem informação no Google
- sexta-feira: sem informação no Google
- sábado: sem informação no Google
- domingo: sem informação no Google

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

### AVALIAÇÕES PARA O SITE (39 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Isabel C. · 4 meses atrás · ★★★★★
   "Atendimento maravilhoso, Raíssa você é especial teu carinho tua atenção teu profissionalismo são muito importantes, desejo tudo de bom pra você e para o salão, meu cabelo ficou lindo eu adorei , você entendeu exatamente o que eu queria.
   Já me sinto tua cliente ☺️
   Muito obrigada!
   Você fez meu dia ficar melhor!🙏❤️❤️"
2. LeiDe M. · 2 meses atrás · ★★★★★
   "Vim de recomendação e recomendo. Fiz alisamento a lazer e tonalizamos. Confio na profissional. Local limpo e arrumado. Não achei o preço caro. Os produtos usados são de qualidade."
3. Ellen R. · 5 meses atrás · ★★★★★
   "Excelente, atendimento impecável, profissionais maravilhosas. Sem contar que possui o alisamento a laser, a técnica para alisamento mais incrível e com resultado inacreditável. Parabéns Raissa pelo belíssimo espaço e incomparáveis serviços."
4. Simone A. · um ano atrás · ★★★★★
   "Frequento este salão há alguns anos e sempre tenho uma experiência maravilhosa! A Raissa é uma profissional  excelente, extremamente atenciosa e competente. Só confio nela para pintar, cortar meu cabelo — sempre entende exatamente o que eu quero e o resultado fica impecável. O ambiente também é super acolhedor e bem cuidado. Recomendo de olhos fechados!"
5. Dayane P. · um ano atrás · ★★★★★
   "Raissa é maravilhosa, sempre que saio do salão, me sinto uma princesa com meus cabelos renovados. Todo carinho e cuidado com as clientes são únicos e especiais. A manicure Dila, que agora faz parte da equipe, também é caprichosa demais e uma baita profissional.
   ❤️"
6. Jaqueline S. · um ano atrás · ★★★★★
   "Já fazem uns dez anos que a Raissa cuida do meu cabelo. Tinha feito um procedimento em outro salão que havia danificado o meu cabelo e somente a Raissa que conseguiu dar um jeito nele. Depois disso, somente ela que cuida dos meus cabelos. Confio de olhos fechados no trabalho dela."
7. Rosimery S. · um ano atrás · ★★★★★
   "A Raissa é uma profissional maravilhosa! Super competente e atenciosa , entrega um trabalho de alta qualidade. Super  Recomendo o alisamento a laser  é maravilhoso!"
8. Kátia H. · 5 anos atrás · ★★★★★
   "Salão maravilhoso com excelentes produtos. A Raíssa é uma excelente profissional, super simpática e dedicada, que se importa com o bem-estar do cliente e qualidade dos produtos para o melhor resultado possível. Adorei as mechas e coloração feitas em meu cabelo, ficou impecável! Ganhou mais uma cliente 🥰"
9. Jessica M. · um ano atrás · ★★★★★
   "A Raissa é uma profissional maravilhosa! Super competente, cuidadosa e caprichosa, entrega um trabalho de alta qualidade. Recomendo de olhos fechados!"
10. Adriana P. · 4 anos atrás · ★★★★★
   "A Raissa é uma querida e muito caprichosa. Marquei para cortar meu cabelo e além do corte ter ficado lindo, ela também fez uma hidratação maravilhosa nele. Gostei tanto que marquei as luzes para o proximo final de semana. Recomendo."
11. Larissa S. · um ano atrás · ★★★★★
   "Melhor salão do Kobrasol! Já faço minha progressiva há 5 anos com A Raissa e não troco!
   Especialista em alisamento ⭐️⭐️⭐️⭐️⭐️"
12. Izabelita R. · um ano atrás · ★★★★★
   "Não tem uma vez que eu não saia realizada e feliz com o resultado do meu cabelo! Ótimo atendimento! Ambiente super agradável"
13. Vinicius V. · 6 anos atrás · ★★★★★
   "Excelente profissional. Depois de algumas decepções atrás de um resultado bom com o platinado do cabelo, fui recomendado a ir na Donna Vivace e estou muito satisfeito. Além do preço super justo ao contrário de alguns outros lugares que elevaram demais o valor... Enfim, nota 10! Recomendo. 😉"
14. ILZA B. · um ano atrás · ★★★★★
   "Faço cabelo com a Raissa há anos! Recomendo muito! Atendimento excelente e produtos de qualidade!"
15. Maria W. · um ano atrás · ★★★★★
   "O salão está de parabéns! Um ótimo atendimento, ambiente impecável e profissionais qualificados!! Super indico!"
16. Karoline A. · 4 anos atrás · ★★★★★
   "Excelente atendimento e super profissional. Explicou as etapas do meu corte do início ao fim, ficou como eu queria!!!! dps de muitas falhas finalmente encontrei uma profissional boa. Voltarei sempre."
17. Mariana P. · um ano atrás · ★★★★★
   "Atendimento excelente!
   A Raissa é simplesmente espetacular!
   O ambiente é limpo, organizado e super aconchegante.
   Super recomendo!"
18. Renata F. · 3 anos atrás · ★★★★★
   "Super recomendo, excelente profissional, cuida dos meus cabelos já uns 4 anos, impecável, bem detalhista.
   A manicure excelente, super cuidadosa, capricha nas unhas."
19. DEILE B. · um ano atrás · ★★★★★
   "Simplesmente maravilhosa!!!  É assim que me sinto todas as  vezes que vou  no Socialite, minha autoestima se eleva em 500%..."
20. JULIANA P. · Editado 3 anos atrás · ★★★★★
   "Ambiente aconchegante, atendimento personalizado, a profissional e proprietária Raissa Cardoso atende com excelência, e um domínio inigualável! Eu não troco por nada! Recomendo milhões de vezes!"
21. Larissa N. · 5 anos atrás · ★★★★★
   "Adorei! Raissa é uma cabelereira excelente. Me atendeu muito bem, meu cabelo ficou lindo."
22. Lis M. · 3 anos atrás · ★★★★★
   "Sou cliente há anos e confio demais no trabalho da proprietária, que é a profissional que atende de forma personalizada e exclusiva. Ambiente super confortável e elegante."
23. Line S. · 5 anos atrás · ★★★★★
   "Atendimento excelente! Raíssa foi super caprichosa em todo o procedimento... adorei! ❤️ Com certeza voltarei outras vezes! 😍"
24. Gabriela A. · 5 anos atrás · ★★★★★
   "Amei o corte de cabelo com a Raissa, sou muito exigente e fiquei bem satisfeita. Recomendo, ela é muito atenciosa!"
25. Bruna S. · 5 anos atrás · ★★★★★
   "Uma profissional de uma sinceridade exemplar , que trabalha com todo amor !
   Adoro o salão Donna Vivace❤️
   Não troco por nada !"
26. Sandra T. · 5 anos atrás · ★★★★★
   "Maravilhosa! Trabalho profissional ímpar. Cabelo macio, brilho, perfeito. Cabeleireira Raíssa competente. Ambiente espetacular. Adoro. Super indico."
27. Su B. · 5 anos atrás · ★★★★★
   "Amei minhas mechas ,corte maravilhoso ,hidratação divina ,colocação de cílios impecável, uma  verdadeira promocional super recomendo 👏🏻🥰👄"
28. Carla S. · 5 anos atrás · ★★★★★
   "Atendimento maravilhoso, meu corte ficou perfeito! Minhas filhas também cortaram e amaram! Super recomendo"
29. Ligia M. · 5 anos atrás · ★★★★★
   "Atendimento maravilhoso! E meu cabelo ficou exatamente como eu queria.. recomendo!"
30. Dayane D. · 6 anos atrás · ★★★★★
   "Atendimento maravilhoso! É a simpatia em pessoa, muito querida e atenciosa.
   Resultado final incrivelmente lindo ❤"
