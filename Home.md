Welcome to the teste wiki!

## Diagrama de Sequência - Fluxo de Afiliação
classDiagram
    class TlAssinatura {
        - ColecaoAssinante colecao
        + criarConta(nroFone: String)
        + listarAssinantes()
    }

    class ColecaoAssinante {
        - List~Assinante~ assinantes
        + buscaFone(nroFone: String): Assinante
        + criaAssinante(nroFone: String): Assinante
        + exibirTodos()
    }

    class Assinante {
        - String nroFone
        - String codigoAssinante
        + Assinante(nroFone: String)
        + getNroFone(): String
        + getCodigoAssinante(): String
        + geraCodigoAssinante()
        + validaCodigo(codigo: String): boolean
    }

    class ProgramaAssinante {
        + main(args: String[])
    }

    TlAssinatura --> ColecaoAssinante : usa
    ColecaoAssinante --> Assinante : contém
    ProgramaAssinante --> TlAssinatura : executa