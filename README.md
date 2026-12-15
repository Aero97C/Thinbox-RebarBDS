# Thinbox ReBarBDS

## Objetivo

Habilitar Resizable BAR em uma plataforma UEFI legada utilizando um componente EFI compatível com seu firmware, sem modificar permanentemente a ROM da placa-mãe.

O componente deve ser carregado pelo firmware antes da inicialização do sistema operacional, preparando os recursos PCI e ACPI necessários para que a GPU utilize uma abertura de memória maior. A inicialização normal do sistema e o Secure Boot devem continuar funcionando.

## Princípio de implementação

A implementação é responsabilidade do agente. Ele deve investigar a máquina, entender o funcionamento do firmware, interpretar o componente disponível, escolher as ferramentas apropriadas e desenvolver seu próprio procedimento de instalação.

Não existe uma sequência universal de comandos. A solução precisa respeitar o modelo da placa, a versão do firmware, a topologia PCI, as capacidades da GPU e a configuração de inicialização existente.

O agente deve:

- Determinar se a plataforma e o componente são compatíveis.
- Registrar o estado inicial e preservar tudo que for necessário para recuperação.
- Integrar o componente à inicialização UEFI, sem substituir o carregador original do sistema.
- Estabelecer a confiança necessária para o componente sem comprometer o Secure Boot, preservando as bases originais e as revogações.
- Realizar um teste reversível antes de tornar a configuração persistente.
- Comprovar o resultado no sistema operacional e verificar sua persistência após reinicialização.

Os métodos, ferramentas, comandos e scripts necessários devem ser determinados pelo próprio agente, com base nas especificações técnicas e nas condições reais da máquina.

## Componente de referência

**M83/Q85 — K4**

- Arquivo: `M83ReBarBds-K4.efi`
- Tipo: driver UEFI x64 nativo.
- SHA-256 do arquivo: `168bdd32bb459f4fc185ff1f82ac183b26bae40f4be0a8c877e3022937762ee5`

Interface do componente:

| Propriedade | Significado |
| --- | --- |
| GUID | `941b7ab1-21db-4e2a-9215-9fe92ad13001` |
| M83BdsMode | Byte: 0 desativado, 1 teste de uma inicialização, 2 persistente |
| M83BdsTrace | Informação de rastreamento |
| M83BdsDetail | Informação detalhada de execução |

A interface acima descreve o componente, não o procedimento para instalá-lo. O executável deve ser fornecido pelo proprietário e sua integridade deve ser verificada antes do uso.

H81, Q77 e outras plataformas exigem componentes compatíveis com seus respectivos firmwares. Não presuma compatibilidade do K4 fora do perfil indicado.

## Critérios de sucesso

O trabalho só está concluído quando houver evidência de que:

- O componente foi executado no boot atual.
- A GPU está funcional e o tamanho do BAR corresponde à configuração pretendida e suportada pelo hardware.
- Os recursos PCI e ACPI estão coerentes.
- O Secure Boot está ativo, com as proteções originais preservadas.
- O sistema operacional inicia normalmente e permanece estável sob carga.
- A configuração persiste após reinicialização.
- A instalação pode ser desfeita, retornando ao estado original.

Um indicador visual de ReBAR, isoladamente, não constitui prova suficiente.

## Limites

Atuar somente em equipamentos autorizados. Não gravar SPI, remover revogações, improvisar alterações de firmware ou desativar permanentemente proteções. Preservar a possibilidade de recuperação física, proteger as chaves de recuperação de disco e obter autorização para mudanças de estado e reinicializações. Se o componente, a compatibilidade ou a recuperação não puderem ser confirmados, interromper e explicar a limitação.

O agente deve apresentar os resultados reais, inclusive falhas, sem inventar evidências ou declarar sucesso prematuramente.
