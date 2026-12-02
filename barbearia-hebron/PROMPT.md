# Tarefa: criar o site de 1 página da Barbearia Hebron

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Hebron" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 247 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999293226?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (247) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Hebron/data=!4m7!3m6!1s0x95273558cd03b5cf:0xe07b4a5804874fe0!8m2!3d-27.6299795!4d-48.6486619!16s%2Fg%2F11r3m7znw_!19sChIJz7UDzVg1J5UR4E-HBFhKe-A
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Hebron — Barbearia em Pte. do Imaruim</title>, e tags Open Graph:
    og:title = "Barbearia Hebron — Barbearia em Pte. do Imaruim"
    og:description = "5,0 estrelas no Google com 247 avaliações. Pte. do Imaruim, Palhoça."
    og:image = "https://barbearia-hebron.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-hebron.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Hebron com letreiro", "Corte degradê feito na Barbearia Hebron"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Hebron
- Tipo: Barbearia
- Endereço: R. José Soares de Oliveira, 164 - Pte. do Imaruim, Palhoça - SC, 88130-513
- Bairro / cidade: Pte. do Imaruim / Palhoça - SC
- Telefone: 048999293226
- Link do WhatsApp (usar nos botões): https://wa.me/5548999293226?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (247 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Hebron/data=!4m7!3m6!1s0x95273558cd03b5cf:0xe07b4a5804874fe0!8m2!3d-27.6299795!4d-48.6486619!16s%2Fg%2F11r3m7znw_!19sChIJz7UDzVg1J5UR4E-HBFhKe-A
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–19:30
- terça-feira: 09:00–19:30
- quarta-feira: 09:00–19:30
- quinta-feira: 09:00–19:30
- sexta-feira: 09:00–19:30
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

### AVALIAÇÕES PARA O SITE (34 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Arthur B. · 4 meses atrás · ★★★★★
   "Já corto lá faz um tempo gosto muito do atendimento  do Gui é um profissional muito bom e como pessoa também recomendo."
2. Vic S. · 4 meses atrás · ★★★★★
   "O melhor da região, esquece! Ambiente descontraído e a rapaziada gente boa demais"
3. Victor F. · 3 meses atrás · ★★★★★
   "Ambiente muito bom, rodei por várias barbearias e na Hebron encontrei um barbeiro com experiência para deixar meu cabelo no estilo que procurava!"
4. Gabriel H. · 4 meses atrás · ★★★★★
   "Atendimento muito profissional, superou minhas expectativas e vou volta mais vezes"
5. Josue T. · 6 meses atrás · ★★★★★
   "Barbearia top 👊
   Ambiente bom, atendimento na parceria e os dois mandam muito bem no corte. Já sou cliente faz anos e sempre saio satisfeito 🔥"
6. João V. · 6 meses atrás · ★★★★★
   "corte de cabelo, atendimento e cuidado pelo cliente de exímia qualidade. Tanto o prezado Barbeiro Guilherme como o barbeiro Alair são profissionais como nunca visto antes. Nota 10/10 para o estabelecimento"
7. BR E. · 6 meses atrás · ★★★★★
   "Ambiente acolhedor, profissionais capacitados, preços justos. Indico de olhos fechados!"
8. Rosane P. · 3 anos atrás · ★★★★★
   "Levei meu filho para cortar o cabelo e adorei o atendimento. Local nota 10, os rapazes são simpáticos e atendem muito bem crianças.  Vou voltar com certeza."
9. Filipe O. · 6 meses atrás · ★★★★★
   "Melhor barbearia da região. Serviço de qualidade e de um preço justo. Excelente!"
10. João S. · 11 meses atrás · ★★★★★
   "Tive uma ótima experiência na barbearia. Profissionais atenciosos, ambiente organizado e um serviço feito com muita dedicação. Dá pra sentir o cuidado desde a chegada até o resultado final. Com certeza voltarei!"
11. Gustavoloren558 · um ano atrás · ★★★★★
   "Ótimo atendimento, profissionais competentes sempre dispostos a prestar um serviço de qualidade,boa localização, já cortei várias vezes é em cada côrte de cabelo que eu fazia, ficava cada vez melhor, ambiente confortável, dicas muito boas, super recomendo, 5 estrelas ⭐"
12. Ingrid S. · um ano atrás · ★★★★★
   "Maravilhosa 😍 muito atenciosos, sobre querer saber o melhor horário pro cliente  até msm na msg que mandam pra saber se ficou tudo certo sobre o serviço. Por mais profissionais assim 🙏, meu menino  é cliente  do Hebron e sempre ficamos satisfeitos, ótimos profissionais nossa melhor opção de cortes de cabelo super indico ❤️parabéns a equipe 👏👏👏👏👏👏"
13. Marcelo M. · um ano atrás · ★★★★★
   "Atendimento excelente, corte de qualidade e ambiente muito bom. A barbearia é bem completa e o Gui é um profissional muito dedicado. Recomendo!"
14. SP_TAVIIIN · um ano atrás · ★★★★★
   "Corto a 5 anos com o guilherme e so tem evoluido cada vez mais a barberia, serviço de qualidade e extremo cuidado com o cliente"
15. Leonardo M. · um ano atrás · ★★★★★
   "Muito bem atendido, ambiente acomoda bem o cliente deixando confortável, serviço de primeira com cortes modernos e atualizados atendendo o gosto do cliente."
16. Jaqueline P. · 2 anos atrás · ★★★★★
   "Fomos super bem atendidos, ambiente limpo e lindo. Pessoal atencioso e muito profissional. Estão de parabéns!!"
17. Luca S. · um ano atrás · ★★★★★
   "Ambiente super limpo e confortável, ótimo atendimento, o profissional GUI super qualificado e talentoso!! Gente finíssima. Melhor barbearia da região✅"
18. Gabzinmaker · um ano atrás · ★★★★★
   "Ótima!!!o barbeiro sempre se comunicando,o espaço é ótimo,tem ar condicionado,tudo do bom e do melhor para o cliente,melhor barbearia qua conheço!!!!"
19. Julio R. · 2 anos atrás · ★★★★★
   "Ótimo atendimento, pessoas simpáticas.
   Ótimos profissionais.
   Minha experiência foi muito boa."
20. Rafazote · um ano atrás · ★★★★★
   "corto já tem tempo, e não me arrependo, atendimento ótimo e trabalho muito bem feito!"
21. Darlan D. · Editado 6 meses atrás · ★★★★★
   "Barbeiros excelentes! Corte perfeito, adapta ao desejo do cliente. Super aprovado 👍"
22. Luiz L. · 2 anos atrás · ★★★★★
   "Servico nuito bom, rapaziada da barbearia muito educado. Sempre prezando pelo bom atendimento, Recomendo."
23. Rafael D. · Editado 2 anos atrás · ★★★★★
   "Excelente atendimento,local climatizado,confortável,e qualidade nos cortes,excelente recepção e barbeiros atenciosos!!Parabéns pelo serviço 👏👏👏👏"
24. Elaine S. · 3 anos atrás · ★★★★★
   "Lugar agradável bem localizado com ótimos profissionais! Meus filhos e meu marido cortam cabelo lá e recomendo."
25. Thayse P. · 5 anos atrás · ★★★★★
   "Fui até a barbearia para cortar o cabelo do meu sobrinho e fomos muito bem atendidos e o corte ficou lindo! Obrigada! Sem dúvidas levarei ele mais vezes."
26. Lucas · 3 anos atrás · ★★★★★
   "Deixa aqui minhas cinco estrelas, mas merecia muito mais!!
   Corto a anos na Barbearia e não tenho dúvidas que é o melhor da região..
   Rapaziada é feraaa🙏🏼👏🏼"
27. Henrique A. · 2 anos atrás · ★★★★★
   "Excelente experiência na barbearia! Profissionais habilidosos, ambiente acolhedor e serviço impecável. Recomendo totalmente!"
28. Ney P. · um ano atrás · ★★★★★
   "Boa barbearia, proficional eficiente e atencioso, fácil de agendar pelo app. Recomendo."
29. Orlando N. · 2 anos atrás · ★★★★★
   "Galera profissional, desde a recepção até o serviço prestado com ideias e sugestões."
30. Guilherme M. · 3 anos atrás · ★★★★★
   "Corto a 3 anos com eles, recomendo afinal o lugar é incrível e trabalho dos barbeiros é excelente."
