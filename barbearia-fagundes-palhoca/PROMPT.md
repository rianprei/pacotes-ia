# Tarefa: criar o site de 1 página da Barbearia Fagundes Palhoça

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Fagundes Palhoça" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 67 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984163655?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (67) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Fagundes+Palho%C3%A7a/data=!4m7!3m6!1s0x95273562783da407:0xbe299a9b807ae9e2!8m2!3d-27.6462149!4d-48.6673827!16s%2Fg%2F11srym2m83!19sChIJB6Q9eGI1J5UR4ul6gJuaKb4
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Fagundes Palhoça — Barbearia em Centro</title>, e tags Open Graph:
    og:title = "Barbearia Fagundes Palhoça — Barbearia em Centro"
    og:description = "5,0 estrelas no Google com 67 avaliações. Centro, Palhoça."
    og:image = "https://barbearia-fagundes-palhoca.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-fagundes-palhoca.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Fagundes Palhoça com letreiro", "Corte degradê feito na Barbearia Fagundes Palhoça"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Fagundes Palhoça
- Tipo: Barbearia
- Endereço: Praça 7 de Setembro, 69 - Centro, Palhoça - SC, 88130-200
- Bairro / cidade: Centro / Palhoça - SC
- Telefone: 048984163655
- Link do WhatsApp (usar nos botões): https://wa.me/5548984163655?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (67 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Fagundes+Palho%C3%A7a/data=!4m7!3m6!1s0x95273562783da407:0xbe299a9b807ae9e2!8m2!3d-27.6462149!4d-48.6673827!16s%2Fg%2F11srym2m83!19sChIJB6Q9eGI1J5UR4ul6gJuaKb4
- Instagram: não tem (não mostrar)
- Serviços listados no Google: wa.me

### Horários (segunda a domingo)
- segunda-feira: 08:30–19:30
- terça-feira: 08:30–19:30
- quarta-feira: 08:30–19:30
- quinta-feira: 08:30–19:30
- sexta-feira: 08:30–19:30
- sábado: 08:30–15:00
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

### AVALIAÇÕES PARA O SITE (15 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Luciane F. · um mês atrás · ★★★★★
   "Atendimento muito bom, acolhedor e profissional. Meu filho adorou o corte de cabelo e só vai cortar com vocês a partir de agora! 👏🏻"
2. Cirlene T. · 3 meses atrás · ★★★★★
   "Eu já cortou aqui a mas de 4 anos super recomendo são tops tá maravilhoso e tem uma moça que corta tbm junto com eles Dandara ela corta bem viu pode ir sem medo"
3. João N. · 6 meses atrás · ★★★★★
   "Dandara cuidou do meu cabelo com muito carinho. Tenho um black Power e é bem difícil achar alguém de confiança para cortar meu cabelo. Ela entende as necessidades de um cabelo black. Barbearia com um espaço bem convidativo, cafezinho e um papo massa com todo mundo que trabalha no local"
4. Brenda L. · 5 meses atrás · ★★★★★
   "Simplesmente salvaram meu cabelo, vou voltar pra continuar ajeitando a cagada que uma cabeleireira lisa fez em mim, se precisarem de alguém que entende de cachos pode confiar neles ❤️"
5. Valéria S. · 6 meses atrás · ★★★★★
   "Ótimo atendimento, muito educados, atenciosos e profissionais. Meu cabelo é cacheado e a Eliana arraza muito cuidando dele. Nota 1.000."
6. Thiago · 6 meses atrás · ★★★★★
   "Ótimo atendimento, recepção boa ambiente confortável fiquei satisfeito com o corte de cabelo, serviço de qualidade recomendo com confiança."
7. Mariana O. · 10 meses atrás · ★★★★★
   "Ótima experiência! Meu cabelo é cacheado e eu sempre corto sozinha por medo de ir em salão/barbearia, mas cortei com a Dandara e ficou lindo!!! Eu adoreiii obrigada"
8. Eliana M. · um ano atrás · ★★★★★
   "Cortei meu cabelo com seu ex barbeiro em 2019, chegando do RJ. No meu aniversário. E assim me tornei cliente do Barbeiro Fagundes. Muito bom ambiente, pessoal que trabalha lá. Deus os abençoe."
9. Matheus J. · 10 meses atrás · ★★★★★
   "A melhor barbearia da grande grande Florianópolis , atendimento nota mil
   Lugar aconchegante e resenha boa"
10. Alisson E. · um ano atrás · ★★★★★
   "Bom dia galera o melhor corte da região do centro da palhoça, venha no melhor barbeiro 💈  da régio. Se quiser ter uma beleza top. Venha na barbearia Fagundes 🤗🤝🙌"
11. Gisah L. · 11 meses atrás · ★★★★★
   "Excelentes profissionais, muito atenciosos e educados. O atendimento é impecável. Estão de parabéns pelo trabalho!"
12. Kerolyn S. · um ano atrás · ★★★★★
   "Único lugar que consegue cortar o cabelo do meu filho, e o atendimento é nota mil"
13. Jociel O. · um ano atrás · ★★★★★
   "São ótimos profissionais super indico ,ambiente clatisado e aconchegante top ....."
14. Edvaldo E. · 3 anos atrás · ★★★★★
   "Sempre corto o cabelo e a barba com eles , atendimento nota 10 e trabalho de primeira qualidade , além do local ser limpo e seguro !Recomendo"
15. Joao A. · 2 anos atrás · ★★★★★
   "Barbearia top, barbeiro experiente e atencioso com os melhores cortes, recomendo."
