# Tarefa: criar o site de 1 página da Barbearia Hart | Barbearia Passa Vinte Palhoça

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Hart | Barbearia Passa Vinte Palhoça" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 171 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991993044?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (171) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Hart+%7C+Barbearia+Passa+Vinte+Palho%C3%A7a/data=!4m7!3m6!1s0x9527358d0f52915d:0x182aaf8550c79291!8m2!3d-27.6389984!4d-48.6674083!16s%2Fg%2F11vxk8cgl9!19sChIJXZFSD401J5URkZLHUIWvKhg
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Hart | Barbearia Passa Vinte Palhoça — Barbearia em Passa Vinte</title>, e tags Open Graph:
    og:title = "Barbearia Hart | Barbearia Passa Vinte Palhoça — Barbearia em Passa Vinte"
    og:description = "5,0 estrelas no Google com 171 avaliações. Passa Vinte, Palhoça."
    og:image = "https://barbearia-hart-barbearia-passa-vinte-pal.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-hart-barbearia-passa-vinte-pal.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Hart | Barbearia Passa Vinte Palhoça com letreiro", "Corte degradê feito na Barbearia Hart | Barbearia Passa Vinte Palhoça"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Hart | Barbearia Passa Vinte Palhoça
- Tipo: Barbearia
- Endereço: R. Pref. Reinoldo Alves, 487 - Passa Vinte, Palhoça - SC, 88132-000
- Bairro / cidade: Passa Vinte / Palhoça - SC
- Telefone: 048991993044
- Link do WhatsApp (usar nos botões): https://wa.me/5548991993044?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (171 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Hart+%7C+Barbearia+Passa+Vinte+Palho%C3%A7a/data=!4m7!3m6!1s0x9527358d0f52915d:0x182aaf8550c79291!8m2!3d-27.6389984!4d-48.6674083!16s%2Fg%2F11vxk8cgl9!19sChIJXZFSD401J5URkZLHUIWvKhg
- Instagram: não tem (não mostrar)
- Serviços listados no Google: sites.appbarber.com.br

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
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

### AVALIAÇÕES PARA O SITE (32 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Jhonatan I. · uma semana atrás · ★★★★★
   "Muito bom o atendimento e o serviço prestado.
   O ambiente também é maravilhoso climatizado muito bom..."
2. Alessandro M. · 4 meses atrás · ★★★★★
   "Gostei muito da experiência. Desde a recepção até o corte, tudo foi muito bem feito. Parabéns à equipe"
3. Gustavo F. · 2 meses atrás · ★★★★★
   "Incrível essa barbearia, recomendo muito você cortar aqui, a melhor que tem, e os barbeiros são muito gente boa"
4. Gustavo C. · 3 meses atrás · ★★★★★
   "ótima barbearia, aconchegante e ótimos profissionais, atencioso e muito simpático, Rick atendeu e fez um ótimo trabalho exatamente da forma em que pedi"
5. GILBERTO S. · 6 meses atrás · ★★★★★
   "Super recomendo, atendimento profissional com cordialidade e simpatia . Sou cliente fiel.
   Parabéns aos profissionais."
6. Marcos V. · 10 meses atrás · ★★★★★
   "Melhor barbearia da palhoça, atendimento muito bom e qualidade do serviço excelente"
7. Maicon C. · um ano atrás · ★★★★★
   "Melhor profissional da Palhoça, não tem erro sempre com o Welinton, e nunca decepciona"
8. Ivo H. · 6 meses atrás · ★★★★★
   "Fui bem atendido, o barbeiro entendeu o que eu queria fazer e o ambiente é limpo e organizado!"
9. Cleylson P. · um ano atrás · ★★★★★
   "Os caras mandam muito bem! Já passei por várias barbearias em Palhoça, mas depois que conheci o serviço deles nunca mais troquei. Já faz 8 meses que corto com o Rick e não penso em mudar."
10. Alian B. · um ano atrás · ★★★★★
   "Excelente barbearia! Atendimento top, o barbeiro é muito caprichoso e sabe exatamente o que faz. Ambiente limpo, organizado e com aquela resenha boa enquanto corta o cabelo. Saí satisfeito demais, com certeza virei cliente fixo!"
11. Mateus M. · um ano atrás · ★★★★★
   "Excelente atendimento, agilidade, profissionalismo e barbeiros muito atenciosos. Local limpo e agradável. Parabéns, continuem assim!  👏"
12. Jhonatan B. · um ano atrás · ★★★★★
   "Excelentes profissionais!
   Mais de 1 ano cortando com eles e nunca me arrependi!
   Atendimento top, pessoal gente boa e manda muito bem nos cortes!
   Recomendo demais!"
13. Anderson P. · um ano atrás · ★★★★★
   "Equipe de profissionais altamente... Qualificados.
   Ambiente aconchegante, atendimento nota: 10!!!
   Recomendo fortemente, já me considero da casa."
14. Laryssa C. · um ano atrás · ★★★★★
   "Atendimento rápido, pontuais e fez o corte do jeito que pedi. Vou voltar mais vezes e recomendo."
15. Emanuel O. · um ano atrás · ★★★★★
   "Atendimento excelente, além de um lugar muito bonito ele conseguiu acertar no meu corte como ninguém acertou antes"
16. Maicon F. · um ano atrás · ★★★★★
   "Lugar perfeito com ambiente agradável, os barbeiros dão atenção e cuidam cada detalhe do corte já voou virar cliente fixo"
17. Davi C. · um ano atrás · ★★★★★
   "Melhor lugar que tem na palhoça, fazem 5 anos que já faço corte de cabelo e barba os caras são feras recomendo muito."
18. Ezze · um ano atrás · ★★★★★
   "Ótimo atendimento, barbeiros que cortam com qualidade, prezam muito pelo bem estar do cliente."
19. Gaab V. · 2 anos atrás · ★★★★★
   "Ótimo atendimento dos meninos, corte perfeito, ambiente top e o preço é ótimo também, super recomendado, fazia tempos que não me agravada tanto um corte e ficou exatamente do jeito que eu pedi."
20. Eduardo L. · um ano atrás · ★★★★★
   "Muito bom, welinton corta com hora marcada e sempre muito pontual. Atendimento de primeira. Consegue sempre cortar como eu peço."
21. Francisco R. · 2 anos atrás · ★★★★★
   "Ótimos profissionais, altamente qualificados e super atenciosos com o cliente, barbearia aconchegante, bonita, bem localizada e organizada e com um preço perfeito."
22. Vinicius G. · um ano atrás · ★★★★★
   "Barbearia de qualidade, tranquila e um bons preços. Frequento desde que abriu e nunca tive problemas, nem com o corte e nem pelo atendimento, super recomendado."
23. Luis F. · um ano atrás · ★★★★★
   "O local e top sempre limpo o clima tbm e maravilhoso pessoal super atencioso profissional  trabalho incrivel super recomendo"
24. Eduardo C. · um ano atrás · ★★★★★
   "Melhor barbearia da palhoça! Profissionais excelente, atendimento nota 10. Indico pra todos amigos e familiares"
25. Natan · um ano atrás · ★★★★★
   "os corte são muito bem feitos, profissionais atenciosos e dispostos. preço bem acessível"
26. Hicosley R. · Editado um ano atrás · ★★★★★
   "Ambiente top e agradável, com proficionais qualificados, e sem dúvida um atendimento muinto bacana, vale a pena conhecer !"
27. Ricardo A. · 2 anos atrás · ★★★★★
   "Espaço confortável, preço bom, ótimos profissionais, e corte excelente. Ótimo atendimento e pensam muito no cliente."
28. Juliano C. · um ano atrás · ★★★★★
   "Muita qualidade nos cortes, ambiente e atendimento espetaculares por um preço top! Recomendo muito"
29. Gilvan J. · um ano atrás · ★★★★★
   "Melhor barbearia Gurizada Genti Boa e o Barbeiro Rick e Nota 10 Super recomendo."
30. Alan B. · um ano atrás · ★★★★★
   "Atendente super atencioso, superou minhas expectativas, super recomendo a barbearia Hart , ambiente bem confortável 😉"
