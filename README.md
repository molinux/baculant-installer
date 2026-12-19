# BaculaNT Installer

[Português](README.md) · [English](README-en.md) · [Español](README-es.md)

Instalador oficial do BaculaNT. Instala o Bacula Community puro ou o BaculaNT.

> **Em desenvolvimento.** A primeira versão (v3.0) ainda não foi lançada. Enquanto
> isso, o instalador anterior continua disponível em
> [bacula_molinux_install](https://github.com/molinux/bacula_molinux_install).

## O que é

O BaculaNT Installer é um programa único que prepara um servidor de backup com
o [Bacula Community](https://www.bacula.org): configura o repositório oficial
da Bacula, instala o catálogo (PostgreSQL, recomendado, ou MySQL), o Director,
o Storage e o Client, e pode instalar a interface web Bacularis.

Ele oferece duas edições:

| Edição | O que instala | Situação |
| --- | --- | --- |
| Bacula Community | Bacula Community puro, dos pacotes oficiais da Bacula | Em desenvolvimento |
| BaculaNT | Bacula Community com plugins e melhorias da Nomaland | Em breve |

## Distribuições suportadas na v3.0

| Distribuição | Versões |
| --- | --- |
| Debian | 12, 13 |
| Ubuntu | 22.04 LTS, 24.04 LTS |
| AlmaLinux, Rocky Linux, Oracle Linux, RHEL | 9, 10 |

Somente amd64 (x86_64). Versões mais antigas estão previstas para a v3.1.

## Instalação

Os pacotes `.deb`, `.rpm` e `.tar.gz` serão publicados na página de
[Releases](https://github.com/molinux/baculant-installer/releases) a partir da
v3.0.

## Suporte

Abra uma [issue](https://github.com/molinux/baculant-installer/issues) ou
escreva para marcusmolinero@nomaland.com.br.

## Parcerias

Desenvolvido e mantido pela [Nomaland Tecnologia](https://www.nomaland.com.br),
representante oficial e exclusiva da Bacula Systems no Brasil e na Venezuela,
com atuação em toda a América Latina.

Bacula® é marca registrada de Kern Sibbald.
