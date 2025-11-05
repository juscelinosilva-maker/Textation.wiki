<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Projeto Textation</title>
<style>
body {
font-family: Arial, sans-serif;
margin: 0;
background-color: #f4f4f4;
}

header {
background-color: #000000;
color: white;
padding: 20px;
text-align: center;
}

nav {
background-color: #333;
overflow: hidden;
}

nav a {
float: left;
display: block;
color: white;
text-align: center;
padding: 14px 16px;
text-decoration: none;
}

nav a:hover {
background-color: #575757;
}

main {
padding: 20px;
background-color: white;
margin: 20px;
border-radius: 8px;
box-shadow: 0 0 5px rgba(0,0,0,0.1);
}

.box {
margin-bottom: 20px;
}

label {
font-weight: bold;
display: block;
margin-bottom: 5px;
}

select {
width: 100%;
padding: 10px;
font-size: 1em;
border-radius: 5px;
border: 1px solid #ccc;
}

#resultado {
margin-top: 30px;
background-color: #e9f5ff;
border-left: 5px solid #0078d7;
padding: 15px;
border-radius: 8px;
font-size: 1.1em;
line-height: 1.6;
}

.destaque {
font-weight: bold;
color: #0078d7;
}

.icone {
margin-right: 6px;
}

footer {
background-color: #000000;
color: white;
text-align: center;
padding: 10px;
position: relative;
bottom: 0;
width: 100%;
}
</style>
</head>
<body>

<header>
<h1>Textation Project</h1>
<p>Descubra o gênero textual ideal com base no objetivo, público, formalidade, meio e contexto.</p>
</header>

<main>
<h2>Qual gênero textual usar?</h2>
<p>Selecione as opções abaixo para ver a sugestão mais adequada.</p>

<!-- Objetivo -->
<div class="box">
<label for="objetivo">Objetivo do texto:</label>
<select id="objetivo">
<option value="">Selecione...</option>
<option value="informar">Informar</option>
<option value="convencer">Convencer ou argumentar</option>
<option value="instruir">Ensinar ou instruir</option>
<option value="narrar">Narrar ou contar uma história</option>
<option value="entreter">Entreter ou emocionar</option>
</select>
</div>

<!-- Público -->
<div class="box">
<label for="publico">Público-alvo:</label>
<select id="publico">
<option value="">Selecione...</option>
<option value="geral">Público geral</option>
<option value="infantil">Crianças</option>
<option value="profissional">Profissional ou técnico</option>
<option value="acadêmico">Acadêmico</option>
</select>
</div>

<!-- Formalidade -->
<div class="box">
<label for="formalidade">Formalidade do uso:</label>
<select id="formalidade">
<option value="">Selecione...</option>
<option value="formal">Formal</option>
<option value="informal">Informal</option>
</select>
</div>

<!-- Meio de Publicação -->
<div class="box">
<label for="meio">Meio de publicação:</label>
<select id="meio">
<option value="">Selecione...</option>
<option value="jornal">Jornal ou revista</option>
<option value="livro">Livro</option>
<option value="site">Site ou blog</option>
<option value="redesocial">Rede social</option>
<option value="academico">Artigo acadêmico</option>
<option value="email">E-mail ou carta</option>
</select>
</div>

<!-- Contexto -->
<div class="box">
<label for="contexto">Contexto de uso:</label>
<select id="contexto">
<option value="">Selecione...</option>
<option value="jornalistico">Jornalístico</option>
<option value="publicitario">Publicitário</option>
<option value="educacional">Educacional</option>
<option value="cotidiano">Cotidiano</option>
<option value="literario">Literário</option>
</select>
</div>

<div id="resultado">
<span class="icone">Selecione as opções acima para ver o gênero textual sugerido.</span>
</div>
</main>

<footer>
<p>©️ 2025 Textation Project. Todos os direitos reservados.</p>
</footer>

<script>
// Elementos
const objetivo = document.getElementById('objetivo');
const publico = document.getElementById('publico');
const formalidade = document.getElementById('formalidade');
const meio = document.getElementById('meio');
const contexto = document.getElementById('contexto');
const resultado = document.getElementById('resultado');

// Base de gêneros com adaptações
const generos = {
informar: {
base: "Notícia, reportagem, artigo informativo",
formal: "Relatório técnico, artigo científico, texto expositivo",
informal: "Post de blog, thread, notícia curta",
caracteristicas: "Objetividade, clareza, dados, fatos verificáveis."
},
convencer: {
base: "Artigo de opinião, propaganda, editorial",
formal: "Dissertação, manifesto, parecer jurídico",
informal: "Post persuasivo, stories, anúncio criativo",
caracteristicas: "Argumentos lógicos ou emocionais, apelos, linguagem impactante."
},
instruir: {
base: "Receita, manual, tutorial",
formal: "Norma técnica, protocolo, instruções de segurança",
informal: "Dica rápida, passo a passo, vídeo explicativo",
caracteristicas: "Sequência lógica, verbos no imperativo, clareza nas etapas."
},
narrar: {
base: "Conto, crônica, romance",
formal: "Biografia, relato histórico, memória",
informal: "História no Instagram, diário, causo",
caracteristicas: "Personagens, tempo, espaço, enredo com tensão e desfecho."
},
entreter: {
base: "Piada, poema, história em quadrinhos",
formal: "Poesia lírica, ensaio literário",
informal: "Meme, thread engraçado, história curta",
caracteristicas: "Criatividade, humor, emoção, ritmo, surpresa ou reflexão."
}
};

function identificarGenero() {
const o = objetivo.value.trim();
const p = publico.value;
const f = formalidade.value;
const m = meio.value;
const c = contexto.value;

// Validação mínima
if (!o) {
resultado.innerHTML = `<span class="icone">Selecione o <strong>objetivo do texto</strong> para começar.</span>`;
return;
}

// Normaliza objetivo
const objKey =
o.includes("convencer") || o.includes("argumentar") ? "convencer" :
o.includes("instruir") || o.includes("ensinar") ? "instruir" :
o.includes("narrar") || o.includes("contar") ? "narrar" :
o.includes("entreter") || o.includes("emocionar") ? "entreter" :
"informar";

const dados = generos[objKey] || {
base: "Gênero textual híbrido",
caracteristicas: "Adaptação conforme contexto, público e suporte."
};

let generoFinal = dados.base;
let caracteristicas = dados.caracteristicas;

// Formalidade
if (f === "formal" && dados.formal) {
generoFinal = dados.formal;
caracteristicas += " Linguagem culta, impessoal, estrutura rígida.";
} else if (f === "informal" && dados.informal) {
generoFinal = dados.informal;
caracteristicas += " Linguagem coloquial, próxima, emojis ou gírias permitidas.";
}

// Meio de publicação
if (m) {
const meioNome = {
jornal: "jornal ou revista",
livro: "livro ou e-book",
site: "site ou blog",
redesocial: "rede social (Instagram, X, etc.)",
academico: "publicação acadêmica",
email: "e-mail ou carta"
}[m] || m;
generoFinal += ` <em>(para ${meioNome})</em>`;
}

// Refinamentos específicos
if (objKey === "entreter" && p === "infantil") {
generoFinal = "Conto infantil, parlenda, história ilustrada";
caracteristicas = "Linguagem simples, rimas, repetições, ilustrações, moral ou diversão.";
}

if (objKey === "informar" && c === "jornalistico") generoFinal = "Notícia, reportagem";
if (objKey === "informar" && c === "educacional") generoFinal = "Texto didático, aula expositiva";
if (objKey === "convencer" && c === "publicitario") generoFinal = "Anúncio, propaganda, copywriting";
if (objKey === "narrar" && c === "literario") generoFinal = "Conto literário, romance, crônica";

// Exibe resultado
resultado.innerHTML = `
<span class="icone">Gênero textual sugerido:</span><br>
<span class="destaque">${generoFinal}</span><br><br>
<span class="icone">Características principais:</span><br>
${caracteristicas}
`;
}

// Eventos em todos os selects
[objetivo, publico, formalidade, meio, contexto].forEach(el => {
el.addEventListener('change', identificarGenero);
});

// Inicializa
identificarGenero();
</script>

</body>
</html>
