# Site REVO Cerâmica

O `index.html` é a página principal e inclui os estilos e imagens do site.

## Deploy automático na Hostinger

O workflow `.github/workflows/deploy-hostinger.yml` envia somente `index.html` para `public_html` via SFTP quando esse arquivo é atualizado na branch `main`. Ele também pode ser executado manualmente em **GitHub → Actions → Deploy to Hostinger → Run workflow**.

Configure estes segredos em **Settings → Secrets and variables → Actions → New repository secret**:

| Segredo | Valor |
| --- | --- |
| `HOSTINGER_SSH_HOST` | IP do FTP exibido nos detalhes SSH/FTP da Hostinger |
| `HOSTINGER_SSH_USER` | Usuário FTP/SSH |
| `HOSTINGER_SSH_PRIVATE_KEY` | Chave privada SSH de deploy |
| `HOSTINGER_SSH_FINGERPRINT` | Fingerprint ED25519 do host exibido em SSH Access (`SHA256:...`) |
| `HOSTINGER_PUBLIC_HTML` | Caminho remoto completo de `public_html` para o domínio `revo.ind.br` |

Na Hostinger, habilite o acesso SSH e adicione a chave pública correspondente em **SSH Access → SSH keys**. Use uma chave dedicada a este deploy. O workflow usa SFTP na porta `65002` e verifica o fingerprint do servidor. O caminho de `public_html` pode ser copiado dos detalhes FTP da Hostinger.

Depois de adicionar os segredos, faça push de uma alteração em `index.html` para `main` ou execute o workflow manualmente. Ele substitui apenas `public_html/index.html`; os arquivos do WordPress permanecem no servidor. Se necessário, limpe o cache da Hostinger após a primeira publicação.

## GitHub Pages

O workflow `.github/workflows/deploy.yml` continua publicando o site no GitHub Pages. Configure a fonte em **Settings → Pages → GitHub Actions**.
