# FairRent Audit — edição offline

Aplicação web independente, em arquivo único, para abrir diretamente no navegador. Não requer servidor, Node.js, Python, Docker, banco de dados, conta, API, chave de acesso, CDN ou conexão com a internet.

## Como abrir

1. Extraia `fairrent-audit-offline.zip`.
2. Abra a pasta `fairrent-offline`.
3. Dê duplo clique em `index.html` (ou use Abrir com → Chrome, Edge ou Firefox).
4. A aplicação inicia com 56 anúncios inteiramente fictícios: 20 oportunidades, 20 superavaliados e 16 próximos do preço justo, conforme as regras do modelo demonstrativo.

Não há etapa de instalação nem comando de terminal. Use Chrome, Edge ou Firefox atualizados para a melhor compatibilidade.

Ao abrir esta edição sobre uma instalação anterior que já tenha dados salvos no mesmo navegador, a aplicação acrescenta os novos anúncios demonstrativos sem substituir os imóveis editados, favoritos ou demais informações locais existentes.

## Identidade visual

A logo enviada foi integrada ao cabeçalho da navegação lateral, ao cabeçalho móvel e ao ícone da aba do navegador. Os arquivos de imagem ficam na pasta `assets/`; mantenha essa pasta junto do `index.html` ao extrair ou mover o projeto.

## Funcionalidades locais

- Dashboard com indicadores e distribuição por bairro.
- Filtros por bairro, finalidade (venda/aluguel), tipo, área, quartos e vagas.
- Cadastro, edição e exclusão de imóveis.
- Estimativa de preço e preço por m² com regras hedônicas locais.
- Classificação em subavaliado, preço justo e superavaliado (limiar configurável em código: ±10%).
- Decomposição explicável com valores Shapley exatos para a função multiplicativa usada no navegador.
- Mapa esquemático offline com pontos clicáveis e cores por classificação (não é um mapa geográfico real).
- Favoritos, histórico de auditorias, buscas salvas e alertas/notificações locais.
- Exportação CSV e backup/restauração JSON.
- Tema escuro/claro.
- Persistência via `localStorage` no navegador atual.

## Transparência sobre o modelo

Esta edição não tenta carregar modelos nem fazer chamadas remotas. A estimativa é uma **função hedônica determinística** com referências sintéticas de preço por m² por bairro e fatores para área, quartos, vagas, suítes, elevador/andar, idade e condomínio. A decomposição é calculada enumerando os subconjuntos das características e computando valores de Shapley exatos para essa função. Portanto, é uma explicação matemática consistente do modelo local, mas não é XGBoost treinado nem a biblioteca SHAP/TreeExplainer.

Os números, bairros e imóveis são fictícios e servem para demonstração técnica. Não use o resultado para decisões de compra, locação, crédito ou avaliação oficial.

## Privacidade e limites

- Nenhuma requisição de rede é feita pelo código da aplicação.
- Os dados ficam no `localStorage` do navegador e perfil atual. Limpar os dados do navegador pode apagá-los.
- Não há login multiusuário, sincronização, push notification, consulta de portais, geocodificação ou mapa com tiles.
- Alertas são avaliados quando o app abre e quando imóveis/regras são criados ou alterados; não existe processamento em segundo plano quando a página está fechada.
- Use **Dados e preferências → Exportar backup completo (JSON)** para fazer backup.

## Estrutura

```text
fairrent-offline/
├── index.html   # aplicação completa (HTML, CSS e JavaScript)
├── assets/
│   ├── fairrent-symbol.png  # símbolo transparente usado na navegação e no cabeçalho
│   ├── fairrent-favicon.png # ícone da aba do navegador
│   └── fairrent-logo.png    # versão completa da marca enviada
└── README.md    # este guia
```
## Abrir detalhes de um anúncio e falar com anunciante

Clique em qualquer área do card do imóvel para abrir a ficha detalhada. Ela exibe características, custos, comparação com a estimativa, comodidades, localização aproximada e pontos que precisam ser confirmados. O botão **Explicar preço** continua abrindo a decomposição do modelo.

Para habilitar contato real em um anúncio cadastrado por você, abra **Editar anúncio**, preencha nome, telefone/WhatsApp e/ou e-mail do anunciante e salve. A ficha passa a oferecer links para WhatsApp, ligação e e-mail, usando os aplicativos configurados no dispositivo. Telefones locais de 10 ou 11 dígitos recebem o código do Brasil (+55) ao montar o link do WhatsApp. Os anúncios fictícios de demonstração exibem contatos claramente identificados como fictícios e não ligam nem enviam mensagens a números de terceiros.

O formulário **Registrar interesse neste dispositivo** permite registrar nome, contato, assunto, mensagem e data desejada para visita. A solicitação fica apenas no armazenamento local do navegador; ela não envia a mensagem ao anunciante. Para os anúncios fictícios, isso é intencional. Os dados de contato informados também entram na exportação CSV e no backup JSON.
