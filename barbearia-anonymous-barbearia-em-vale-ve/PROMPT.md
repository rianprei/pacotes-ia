# Tarefa: criar o site de 1 página da Barbearia Anonymous - Barbearia em Vale Verde, Palhoça

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Anonymous - Barbearia em Vale Verde, Palhoça" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 146 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999265850?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (146) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Anonymous+-+Barbearia+em+Vale+Verde,+Palho%C3%A7a/data=!4m7!3m6!1s0x9527358dc7f642a3:0x11bec535146bb31f!8m2!3d-27.648277!4d-48.7103311!16s%2Fg%2F11j91nsctx!19sChIJo0L2x401J5URH7NrFDXFvhE
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Anonymous - Barbearia em Vale Verde, Palhoça — Barbearia em Caminho Novo</title>, e tags Open Graph:
    og:title = "Barbearia Anonymous - Barbearia em Vale Verde, Palhoça — Barbearia em Caminho Novo"
    og:description = "5,0 estrelas no Google com 146 avaliações. Caminho Novo, Palhoça."
    og:image = "https://barbearia-anonymous-barbearia-em-vale-ve.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-anonymous-barbearia-em-vale-ve.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Anonymous - Barbearia em Vale Verde, Palhoça com letreiro", "Corte degradê feito na Barbearia Anonymous - Barbearia em Vale Verde, Palhoça"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Anonymous - Barbearia em Vale Verde, Palhoça
- Tipo: Barbearia
- Endereço: Av. Paulo Roberto Vidal, 58 - Caminho Novo, Palhoça - SC, 88132-599
- Bairro / cidade: Caminho Novo / Palhoça - SC
- Telefone: 048999265850
- Link do WhatsApp (usar nos botões): https://wa.me/5548999265850?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (146 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Anonymous+-+Barbearia+em+Vale+Verde,+Palho%C3%A7a/data=!4m7!3m6!1s0x9527358dc7f642a3:0x11bec535146bb31f!8m2!3d-27.648277!4d-48.7103311!16s%2Fg%2F11j91nsctx!19sChIJo0L2x401J5URH7NrFDXFvhE
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 10:00–20:00
- terça-feira: 10:00–20:00
- quarta-feira: 10:00–20:00
- quinta-feira: 10:00–20:00
- sexta-feira: 10:00–20:00
- sábado: 10:00–18:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 2 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg

### AVALIAÇÕES PARA O SITE (17 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Jadailson N. · 5 dias atrás · ★★★★★
   "Muito boa. Sempre bem atendido. Super recomendo. Espaço agradável. Papo agradável."
2. Lucas R. · Editado um mês atrás · ★★★★★
   "Simplesmente sensacional!
   Desde o momento em que cheguei, fui muito bem recebido — o ambiente é moderno, limpo e super confortável. A equipe é atenciosa e realmente entende do que faz. O barbeiro foi detalhista, caprichou no corte e ainda deu várias dicas de cuidados com o cabelo e a barba. Saí de lá me sentindo outro!
   Com certeza virei cliente fixo. 👊✂️🔥"
3. Cristiano M. · um ano atrás · ★★★★★
   "Minha experiência na Anonymous é sempre satisfatória. Possuem excelentes profissionais, trabalham com materiais de qualidade, horários flexíveis e estão sempre atualizados nas principais tendências de cortes de cabelo/barba. Passar na Anonymous é certeza de ficar bem alinhado."
4. Nexus · um ano atrás · ★★★★★
   "Melhor barbearia da palhoça, já fui em várias mas só aqui que acertaram meu corte do jeito que eu queria! Se eu pudesse dava mil estrelas, os guri são fera."
5. Keven S. · um ano atrás · ★★★★★
   "Ambiente muito bom limpo e organizado os barbeiros são bem cuidadosos e todos muito simpáticos o corte ficou sem palavras jamais visto"
6. Jonathan L. · 2 anos atrás · ★★★★★
   "Procurando uma barbeiro que te deixe estiloso e ainda por cima te faça dar boas risadas?
   Confiança desde os primeiros meses da barbearia até hoje e nunca me arrependi.
   O barbeiro Arthur sempre solicito e atencioso, recomendo a todos da região."
7. Felipe S. · 2 anos atrás · ★★★★★
   "Corte perfeito, como sempre!
   Os barbeiros são sensacionais!
   Arthur é gente boa demais!!!
   Sou um dos clientes mais antigos, corto cabelo aqui há 05 anos.
   Barbearia inovando sempre!
   Ambiente super agradável.
   Super recomendo!!!!"
8. Bryan G. · um ano atrás · ★★★★★
   "A melhor de palhoça, os barbeiros são sem palavras e o ambiente muito descontraído! Gosto demais"
9. Charles L. · 3 anos atrás · ★★★★★
   "Me chamo Charles lamounieu, fiz um corte de cabelo com o Sr. Arthur, ficou o melhor corte que fiz até hoje aqui na grande Florianópolis, um excelente profissional, corte na tesoura e pra poucos e ele sabe fazer isso como ninguém 🙌👏👏👏"
10. Milena L. · 2 anos atrás · ★★★★★
   "O atendimento maravilhoso os guris são bom! Eles fazem milagre recomendo muito viu😄"
11. Jamille C. · 2 anos atrás · ★★★★★
   "Meu filho é autista e o moço com toda paciência conseguiu fazer o pezinho coisa que ele nunca deixou nenhum barbeiro fazer... super recomendo a Barbearia e o Barbeiro Thiago"
12. Alex C. · Editado 2 anos atrás · ★★★★★
   "Ótimos profissionais, bom atendimento
   Sempre faço minhas luzes  com Arthur
   Super recomendo"
13. Djoy K. · um ano atrás · ★★★★★
   "Excepcionais! Ótimo atendimento! Os cara são show de bola na recepção de alguém!"
14. Paulo T. · um ano atrás · ★★★★★
   "Barbearia TOP, bom atendimento, confortável, ambiente grato e um trabalho de qualidade e capricho."
15. Daniel T. · 2 anos atrás · ★★★★★
   "Rapazeada da barbearia são gente fina e mandam bem nos cortes. Ambiente tranquilo, confortável e atendimento top. Parabéns!!"
16. Rafael O. · 2 anos atrás · ★★★★★
   "Rapaziada boa de mais tanto no profissionalismo como na resenha estão de parabéns"
17. Fabio A. · 2 anos atrás · ★★★★★
   "Excelentes profissionais, eu e meu filho cortamos lá. Os únicos que acertaram meu cabelo."
