# Como contribuir

Obrigado pelo interesse em contribuir com este repositório! Este guia resume o fluxo básico para propor alterações.

## Antes de começar

- Veja as [issues abertas](../../issues) para conferir se já existe algo relacionado ao que você pretende fazer.
- Se for uma mudança maior, abra uma issue antes para alinhar a ideia com a equipe.

## Fluxo de contribuição

1. Faça um fork do repositório (ou clone, se você tiver acesso direto):

   ```bash
   git clone https://github.com/Resenha4Devs/Repositorio-modelo.git
   cd Repositorio-modelo
   ```

2. Crie uma branch a partir da branch principal, com um nome descritivo:

   ```bash
   git checkout -b feat/nome-da-mudanca
   ```

   Use prefixos como `feat/`, `fix/`, `docs/` ou `chore/` conforme o tipo de alteração.

3. Faça suas alterações mantendo o escopo focado: uma branch/PR por assunto.

4. Faça commits com mensagens claras, no imperativo e resumindo o que mudou, por exemplo:

   ```text
   docs: adiciona guia de contribuição
   fix: corrige link quebrado no README
   ```

5. Envie a branch e abra um Pull Request:

   ```bash
   git push origin feat/nome-da-mudanca
   ```

   Ao abrir o PR, preencha o template do repositório, descreva o que foi alterado e referencie a issue relacionada (por exemplo, `Closes #1`).

## Boas práticas

- Mantenha o PR pequeno e fácil de revisar.
- Atualize a documentação quando a mudança afetar o uso do projeto.
- Responda aos comentários da revisão e, se precisar ajustar algo, faça novos commits na mesma branch.
- Evite incluir arquivos pessoais, credenciais ou alterações não relacionadas no PR.

## Dúvidas

Se algo não estiver claro, abra uma issue descrevendo a dúvida ou o problema encontrado. Quanto mais contexto você incluir (passos para reproduzir, comportamento esperado e atual), mais fácil será ajudar.
