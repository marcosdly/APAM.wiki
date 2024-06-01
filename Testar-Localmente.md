## WSL

Docker utiliza WSL2 para emular uma distribuição Linux de forma mais eficiente do que uma máquina virtual convencional. <sup>[^1]</sup> Docker também é capaz de rodar em uma máquina virtual com Hyper-V, porém, as vantagens em consumo de recursos de hardware e velocidade de execução providas naturalmente por WSL convém às necessidades deste projeto. <sup>[^2]</sup> WSL é a maneira recomendada de rodar containers Docker nesse repositório.

O comando `wsl` está disponível por padrão no Windows 10 versão 2004 e superior (Build 19041 e superior) ou o Windows 11. Verifique a existência do comando utilizando um terminal como `cmd.exe` ou `powershell.exe`. Rode:

```batch
wsl --version
```

Você deve receber um output parecido com esse:

```
WSL version: 2.1.5.0
Kernel version: 5.15.146.1-2
WSLg version: 1.0.60
MSRDC version: 1.2.5105
Direct3D version: 1.611.1-81528511
DXCore version: 10.0.25131.1002-220531-1700.rs-onecore-base2-hyp
Windows version: 10.0.22621.3593
```

Caso contrário ou caso o comando não exista, acesse o guia oficial da Microsoft para [instalar e ativar WSL em versões mais antigas do Windows](https://learn.microsoft.com/pt-br/windows/wsl/install-manual).

Virtualização de hardware <sup>[^3]</sup> <sup>[^4]</sup> também é necessária e deve estar ativada por padrão caso seu hardware e versão do Windows suporte. Caso contrário, procure [ativá-la em sua BIOS](https://www.virtualmetric.com/blog/how-to-enable-hardware-virtualization) e [ativá-la em seu Windows](https://docs.docker.com/desktop/troubleshoot/topics/#virtualization). Localização de opções de configuração na interface da BIOS variam entre modelos e marcas de placa-mãe. É razoável procurar guias sobre como ativar virtualização de hardware (também conhecido como Hyper-V ou Intel VT) ou sobre navegar em geral na BIOS de sua placa-mãe em específico.

> [!NOTE]
> Atualizações para o WSL chegam através do Windows Update. É possível checar manualmente por atualizações.

### Requisitos mínimos

- WSL 1.1.3.0
- Windows 11 21H2 ou Windows 10 21H2
- Virtualização de hardware <sup>[^3]</sup> <sup>[^4]</sup>

### Setup

Tenha certeza de estar utilizando versão 2 do kernel WSL:

```batch
wsl --set-default-version 2
```

> [!IMPORTANT]
> Não é necessário instalar uma distribuição Linux manualmente.

> [!IMPORTANT]
> É possível integrar docker com outras distribuições instaladas e rodar comandos Docker a partir delas, mas isso não é recomendado. Transferir dados e arquivos é consideravelmente mais rápido a partir do Windows.

[^1]: https://docs.docker.com/desktop/wsl/
[^2]: https://docs.docker.com/desktop/install/windows-install/
[^3]: https://docs.docker.com/desktop/troubleshoot/topics/#virtualization
[^4]: https://www.virtualmetric.com/blog/how-to-enable-hardware-virtualization
