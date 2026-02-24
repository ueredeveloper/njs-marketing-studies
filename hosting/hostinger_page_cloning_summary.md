# Resumo: Estrutura Própria e Clonagem de Páginas (Hostinger)

Este documento detalha o processo de configuração de estrutura própria de hospedagem e os métodos para clonar páginas de vendas de produtores, permitindo maior controle sobre o tráfego e instalação de pixels.

## 1. Infraestrutura Básica

*   **Hospedagem:** Hostinger (Escolhida pelo custo-benefício e SSL gratuito).
*   **CMS:** WordPress (Instalação automática via painel da Hostinger).
*   **Construtor Visual:** Elementor (Plugin essencial para editar as páginas).

## 2. Métodos de Clonagem de Página

Existem duas formas principais de clonar a página do produtor para o seu domínio:

### Método A: Arquivo do Produtor (Recomendado)
1.  O produtor disponibiliza o arquivo da página (geralmente `.json` do Elementor ou HTML).
2.  No WordPress/Elementor, use a opção de **Importar Template**.
3.  Carregue o arquivo fornecido.

### Método B: Clonagem via Código (outerHTML)
Utilizado quando o produtor **não** fornece o arquivo do template.
1.  Acesse a página de vendas original no navegador.
2.  Abra o console do desenvolvedor (F12 ou Botão Direito > Inspecionar).
3.  Identifique a tag `<html>` ou o container principal do conteúdo.
4.  Clique com botão direito no código > **Copy** > **Copy outerHTML**.
5.  No seu Elementor, arraste um widget de **HTML**.
6.  Cole o código copiado.
    *   *Atenção:* Este método pode exigir ajustes manuais se o CSS (estilo) não for carregado corretamente.

## 3. Edição e Segurança

Após clonar a estrutura, é obrigatório realizar as seguintes alterações para garantir a comissão e a confiança:

*   **Links de Afiliado:** Substitua o link de **todos** os botões de compra pelo seu link de checkout da Hotmart (GoHotmart).
*   **WhatsApp:** Altere o número/link do botão de suporte para o seu WhatsApp.
*   **Segurança (SSL):** Certifique-se de que o certificado SSL está ativo na Hostinger (cadeado ao lado da URL). A página clonada é apenas uma ponte; o pagamento seguro ocorre no ambiente da Hotmart.

## 4. Considerações de Longo Prazo e Riscos

Embora a clonagem seja uma estratégia poderosa, é importante estar ciente dos seguintes pontos para garantir a sustentabilidade:

*   **Manutenção:** A página clonada é uma cópia estática. Se o produtor atualizar a página de vendas original (preço, vídeo, depoimentos), sua página ficará desatualizada. É sua responsabilidade verificar e aplicar as atualizações periodicamente.
*   **Termos de Afiliação:** Verifique sempre as regras do produtor. Alguns podem proibir explicitamente a clonagem da página de vendas. Ignorar isso pode levar à perda da afiliação.
*   **Dependência do CSS/Estilo (Método B):** Ao usar o `outerHTML`, sua página pode "quebrar" visualmente se o produtor alterar os arquivos de estilo (CSS) no servidor de origem. O método de importar o arquivo `.json` (Método A) é mais robusto contra isso.
*   **Custo Recorrente:** Lembre-se que hospedagem e domínio são custos anuais. Embora baixos na Hostinger, eles existem e devem ser considerados no cálculo do seu ROI (Retorno Sobre Investimento).

---
*Fonte: Aula Youtube - https://www.youtube.com/watch?v=zAq1ZeQupvY*