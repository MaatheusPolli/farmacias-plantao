# Farmácias de plantão

Abra `dist/index.html` e importe um CSV separado por ponto e vírgula com o cabeçalho `municipio;farmacia;endereco;inicio;fim;fonte`. Filtre por cidade, farmácia ou endereço e examine os períodos fornecidos. A ferramenta não determina automaticamente se uma farmácia está aberta.

Os dados são fornecidos pelo usuário, não verificados e desaparecem ao recarregar. A coleta e a atualização automática com fontes locais estão pendentes. Confirme os horários diretamente com a farmácia ou fonte oficial local antes de sair.

Projeto estático sem dependências. Execute `node --test tests/*.test.js` para testar importação e busca. O planejamento está em `docs/`, pasta ignorada pelo Git.
