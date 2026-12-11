# Meu Bolso 1.0

Primeira versão oficial, desenvolvida como PWA (HTML, CSS e JavaScript, sem bibliotecas externas). Interface em português do Brasil. O aplicativo inicia vazio, sem login e sem cadastro.

## Publicar e testar

1. Faça backup dos dados da versão anterior, se houver. O armazenamento desta versão é independente; os backups antigos não são compatíveis automaticamente.
2. Preferencialmente crie um repositório novo chamado `Meu-Bolso-App` no GitHub para preservar o projeto acadêmico anterior.
3. Extraia o ZIP. Envie **todos os arquivos** para a raiz do repositório (não envie o ZIP nem uma pasta extra).
4. Vá em Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
5. Abra o endereço HTTPS fornecido pelo GitHub Pages e aguarde o carregamento inicial. Em Android, abra pelo Chrome e use o menu Instalar aplicativo / Adicionar à tela inicial. No iPhone, use Safari > Compartilhar > Adicionar à Tela de Início.
6. Depois de carregar e instalar, desligue a internet. Abra novamente e registre uma movimentação. Feche, reabra e confira o valor. Religue a internet e confira novamente.

## Recursos

- Receitas/despesas em centavos inteiros, edição, exclusão, categorias e data.
- Saldo acumulado e resumo do mês atual. Gráfico interativo de 1, 3 e 6 meses.
- Últimas movimentações em área rolável, botão Ver todas, pesquisa e filtros por tipo/mês.
- Metas independentes do saldo; despesas fixas com registro manual de pagamento (sem débito automático).
- Relatórios com saldo acumulado, categorias e comparativo mensal. A exportação de PDF usa a opção Salvar como PDF da impressão do navegador; disponibilidade depende do dispositivo.
- Tema claro/escuro, ocultação de valores, exportação e restauração de backup JSON (restauração substitui dados existentes).
- IndexedDB local, service worker para arquivos offline, manifesto e ícones.

## Limitações e cuidados

- Dados ficam no dispositivo/perfil do navegador. Não há conta, nuvem nem sincronização entre dispositivos. Limpar dados do navegador ou desinstalar pode apagar os registros. Faça backups periódicos e guarde-os com segurança: o JSON não é criptografado.
- Não é um APK; é uma PWA instalável por HTTPS. O primeiro acesso precisa de internet e a instalação offline depende de o service worker concluir o cache. Não abra o HTML diretamente para testar a instalação.
- O ícone de lançamento é uma adaptação vetorial simplificada da carteira aprovada, sem texto embutido, pois o sistema mostra o nome abaixo.
- Para futuras atualizações, altere o nome do cache em `sw.js` junto com os arquivos atualizados.
- Validação: sintaxe JavaScript, manifesto e cálculos básicos verificados; navegador local bloqueado pelo ambiente de teste. Teste real no celular e publicação ainda pendentes.
