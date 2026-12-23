# Vault Project

**Estúdio de personagens com IA para criadores de conteúdo.** Projeto pessoal, em desenvolvimento.

> **Vitrine do projeto.** O código é privado: é um produto em desenvolvimento. Aqui estão a proposta, como a plataforma protege direitos de imagem e as decisões de arquitetura.

*English summary: a Brazilian AI character studio for content creators. You create a consistent, hyper-realistic character and make videos with it: record yourself, collaborate with invited people, or recreate a trend. Consent and image rights are built into every step: only people who authorized it can appear, and nothing that infringes gets through. Built from scratch with Node.js, TypeScript, PostgreSQL and AWS.*

## Para quem
Para quem quer crescer produzindo vídeos com IA, sem dor de cabeça jurídica.

- **Personagens hiper-realistas e idênticos em todos os vídeos:** o mesmo rosto em todos os ângulos. O seu personagem vira a sua marca.
- **Troque de visual sem regravar** *(em desenvolvimento)*: roupa e acessórios mudam, o personagem continua o mesmo.
- **Publique com tranquilidade:** a proteção de imagem e de direitos já vem embutida. O que infringe não passa.
- **Feito no Brasil**, com pagamento por Pix.

## Três formas de fazer vídeo

| Modo | Você envia | Sai | Proteção |
|---|---|---|---|
| **Grave você** | Um vídeo seu | Você vira o personagem; cena e voz continuam | Só o seu rosto, já verificado, pode aparecer |
| **Colaboração** | Um vídeo seu com outras pessoas | Você vira o personagem; os convidados continuam como são | Cada rosto precisa ser seu ou de alguém que aceitou o convite |
| **Recriar trend** | Um vídeo de referência | O seu personagem fazendo o mesmo movimento, no cenário escolhido | Nada do vídeo original aparece no resultado |

## Telas
> Telas reais da plataforma, rodando com os simuladores e **dados fictícios**. Os personagens aparecem como ilustrações de demonstração; no produto, são retratos hiper-realistas gerados por IA.

### Novo vídeo
Escolha o modo, envie o vídeo e o personagem. Antes de qualquer cobrança, a plataforma mostra quantos créditos o vídeo vai usar.

![Novo vídeo: os três modos, o vídeo e a escolha do personagem](telas/01-novo-video.webp)

### Personagens
Cada personagem nasce com 4 imagens de referência (corpo inteiro, frente, perfil e três quartos) a partir da mesma imagem principal: o rosto não muda entre os ângulos.

![Personagens com as quatro imagens de referência](telas/02-personagens.webp)

### Fila
Cada vídeo mostra em que etapa está. Em "Com problema", um vídeo bloqueado pela proteção de consentimento: apareceu alguém que não autorizou, a plataforma explica o motivo, **nada foi cobrado** e dá para pedir revisão humana.

![Fila com um vídeo aguardando confirmação, um gerando e um bloqueado pela proteção](telas/03-fila.webp)

### Etapas de um vídeo
Do recebimento ao vídeo pronto, com o histórico de cada etapa.

![Etapas de um vídeo pronto, com o histórico](telas/04-etapas-do-video.webp)

### Créditos
Pacotes comprados por Pix e o extrato completo. Créditos não expiram e voltam sozinhos quando algo falha ou é bloqueado.

![Pacotes de créditos e extrato](telas/06-creditos.webp)

### Conta e colaboradores
O rosto verificado do criador e os convites de colaboração, com quem já autorizou e quem ainda não aceitou.

![Conta com o rosto verificado e os colaboradores](telas/07-conta.webp)

### O que o convidado vê
O convidado abre o link sem precisar de conta, lê o termo, tira a selfie e autoriza. Pode revogar a qualquer momento pelo mesmo link.

![Página do convite para colaborar, com o termo e a selfie](telas/08-convite-colaborador.webp)

### No celular
<img src="telas/09-celular-novo-video.webp" alt="Novo vídeo no celular" width="260">

## Como os direitos ficam protegidos
**Consentimento em primeiro lugar.**
- Para usar o próprio rosto, o criador faz uma verificação facial. Pela LGPD, a plataforma guarda só o identificador da biometria, nunca a foto.
- Para gravar com outras pessoas, o criador envia um convite. O convidado lê o termo, faz a própria verificação e aceita. Data, versão do termo e aceite ficam registrados, e ele pode revogar a qualquer momento: o rosto dele é apagado.
- Antes de gerar, o vídeo é conferido quadro a quadro. Todo rosto encontrado precisa ser de alguém que autorizou.

**Moderação precisa: bloqueia o que infringe e libera o resto.**
- Pedir um personagem ou uma pessoa famosa **pelo nome** é barrado. Traços e estilos são livres: "encanador de bigode e boné vermelho" passa.
- Se a imagem gerada ficar parecida demais com uma pessoa famosa, ela é bloqueada.
- Uma foto enviada com rosto real só passa se for o rosto verificado do próprio usuário.
- Música: no "Recriar trend", o vídeo sai sem o áudio original, e a música entra pela biblioteca licenciada da própria rede social.
- **Bloqueio da plataforma nunca custa crédito:** o valor volta sozinho, e o usuário pode pedir revisão humana.

## Decisões de arquitetura
- **Trabalho pesado fora da requisição.** Gerar vídeo leva minutos, então os pedidos entram numa fila e são processados por um worker separado. A API responde na hora, e uma falha pode ser tentada de novo sem perder o pedido.
- **Créditos com estorno automático.** O uso é cobrado em créditos, comprados por Pix. Toda etapa que falha ou é bloqueada pela moderação devolve o valor.
- **Cada serviço externo tem um simulador.** Pagamento, reconhecimento facial e geração podem ser ligados um de cada vez, então o produto inteiro roda e é testado sem gastar com APIs.
- **25 testes automatizados** cobrindo a fila, os créditos, os três modos, o consentimento e a moderação.

```mermaid
flowchart LR
  C["Criador"] --> ID["Verificação facial e convites (consentimento)"]
  C --> CR["Créditos (Pix)"]
  ID --> API["API"]
  CR --> API
  API --> MOD1{"Moderação do pedido"}
  MOD1 --> Q["Fila"]
  Q --> W["Worker de geração"]
  W --> MOD2{"Conferência do resultado"}
  MOD2 -->|"liberado"| ENT["Vídeo entregue"]
  MOD2 -->|"bloqueado"| EST["Crédito devolvido"]
```

## Stack
Node.js · TypeScript · Fastify · PostgreSQL · AWS · Pix (Mercado Pago) · ffmpeg · Vitest

## Meu papel
Idealizei, arquitetei e desenvolvi o produto do zero.

---

[Portfólio](https://guilhermetrent.com.br) · [LinkedIn](https://www.linkedin.com/in/guilhermetrent/) · [Outros projetos](https://github.com/guilherme-trent)

<sub>© 2026 Guilherme Trent. Textos, telas e design não podem ser reutilizados sem autorização.</sub>
