<html>
<body>
<!--StartFragment--><h2 dir="ltr" aria-level="4">Segurança, monitoramento e limitações</h2>
<p dir="ltr">Esta página reúne como a Almia protege o acesso e os dados, como a aplicação é monitorada em produção e quais são as limitações conhecidas.</p>
<hr>
<h3 dir="ltr" aria-level="5">1. Segurança</h3>
<h4 dir="ltr" aria-level="6">Autenticação e autorização</h4>
<ul dir="ltr">
<li><strong>Login com e-mail e senha</strong>, com emissão de <strong>JWT</strong> (validade de 8 horas).</li>
<li>Senhas armazenadas com <strong>hash bcrypt</strong> (custo 10). Nunca são guardadas em texto puro.</li>
<li><strong>Dois perfis</strong>: <code dir="ltr">gestor</code> (acesso total, incluindo configurações da clínica e criação de usuários) e <code dir="ltr">recepcao</code> (operação do dia a dia).</li>
<li>Todas as rotas da API, exceto login, <code dir="ltr">GET /api/health</code> e o webhook do WhatsApp, exigem token válido.</li>
<li>Cada dado pertence a uma clínica (<code dir="ltr">ownerId</code>), e as consultas são filtradas pelo usuário autenticado.</li>
<li>No front-end, o token fica no <code dir="ltr">localStorage</code>. Em caso de resposta 401, a sessão é encerrada automaticamente.</li>
<li>O cadastro de usuários é feito pela equipe Almia (não há auto-cadastro). A redefinição de senha é feita pelo gestor ou pelo suporte, via script administrativo.</li>
</ul>
<h4 dir="ltr" aria-level="6">Proteções da API</h4>
<ul dir="ltr">
<li><strong>CORS restrito</strong> às origens autorizadas (<code dir="ltr">almia.pro</code>, <code dir="ltr">www.almia.pro</code> e ambiente local de desenvolvimento), configurável por <code dir="ltr">CORS_ORIGINS</code>.</li>
<li><strong>HTTPS</strong> no front-end e no back-end (Hostinger).</li>
<li><strong>Segredos somente em variáveis de ambiente</strong>, nunca no repositório.</li>
<li>Varredura automática de segredos (GitGuardian) e análise estática de segurança (SonarCloud) nos PRs.</li>
</ul>
<h4 dir="ltr" aria-level="6">Variáveis de ambiente do back-end (Hostinger)</h4>
<div dir="ltr">
Variável | Função
-- | --
JWT_SECRET | Segredo de assinatura dos tokens (mínimo de 16 caracteres, recomendado 32 ou mais)
WHATSAPP_OWNER_ID | Clínica à qual as mensagens recebidas pelo webhook do WhatsApp são atribuídas
CORS_ORIGINS | Origens permitidas, separadas por vírgula (opcional; há padrão seguro)
NEW_RELIC_LICENSE_KEY | Chave de ingestão do New Relic (sem ela o agente não inicia)
NEW_RELIC_APP_NAME | Nome do app no painel (almia-api)
NEW_RELIC_NO_CONFIG_FILE | true, para configurar só por variáveis de ambiente
NEW_RELIC_LOG | stdout, para o log do agente sair nos logs de execução da Hostinger

</div>
<hr>
<h3 dir="ltr" aria-level="5">3. LGPD e privacidade no monitoramento</h3>
<p dir="ltr">A Almia trata dados pessoais e de saúde (pacientes e conversas de WhatsApp). Por isso:</p>
<ul dir="ltr">
<li>O agente do New Relic <strong>não envia o corpo das requisições nem das respostas</strong>. Mensagens de pacientes, nomes, telefones e dados clínicos não são transmitidos à ferramenta.</li>
<li>Cabeçalhos de autenticação (<code dir="ltr">Authorization</code>) não são coletados, e o token JWT não sai do sistema.</li>
<li>O New Relic recebe métricas de desempenho (tempos, contagem de requisições, rotas) e informações de erro (mensagem e stack trace).</li>
<li>Como mensagens de erro podem, em tese, citar um valor, o código evita incluir dados pessoais em mensagens de exceção.</li>
<li>A política de privacidade da aplicação está disponível em <code dir="ltr">almia.pro/privacidade.html</code>.</li>
</ul>
<hr>
<h3 dir="ltr" aria-level="5">4. Limitações conhecidas</h3>
<ul dir="ltr">
<li><strong>Sem alertas automáticos</strong>: o monitoramento é feito consultando o painel do New Relic. Alertas de taxa de erro, tempo de resposta e indisponibilidade são uma evolução prevista.</li>
<li><strong>Monitoramento apenas do back-end</strong>: o front-end estático (Hostinger) não tem instrumentação de navegador.</li>
<li><strong>Sem recuperação de senha automática</strong>: a redefinição depende do gestor ou do suporte Almia.</li>
<li><strong>Sem autenticação multifator</strong> nem login social.</li>
<li><strong>Token no <code dir="ltr">localStorage</code></strong>: prática comum em SPAs, porém mais exposta a XSS do que cookies <code dir="ltr">httpOnly</code>. Mitigada pela expiração curta do token (8 horas) e pelo CORS restrito.</li>
<li><strong>Um webhook de WhatsApp por instalação</strong>: as mensagens recebidas são atribuídas a uma única clínica, definida em <code dir="ltr">WHATSAPP_OWNER_ID</code>. Operação com várias clínicas simultâneas exigiria mapear o número de destino para a clínica.</li></ul><!--EndFragment-->
</body>
</html>