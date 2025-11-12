## Diagrama de Sequência - Fluxo de Afiliação

```mermaid
sequenceDiagram
    actor V as Voluntário
    participant UI as InterfaceSistema
    participant SC as ServicoCandidato
    participant SV as ServicoValidacao
    participant ST as ServicoTermo
    participant SE as ServicoEmail
    participant SA as ServicoAfiliacao
    participant CIT as ColecaoItensTermo
    participant IT as ItemTermo
    participant Alice@{ "type" : "collections" }


    Note over V, SA: Fluxo Principal - Solicitação de Afiliação

    V->>UI: acessarPaginaAfiliação()
    UI-->>V: exibirFormularioInicial()

    V->>UI: informarEmailCPF(email, cpfOuCnpj)
    UI->>SC: buscarPorEmailCPF(email, cpfOuCnpj)
    alt Email/CPF já existe
        SC-->>UI: Candidato existente
        UI-->>V: exibirMensagemErro("Já existe cadastro")
    else Email/CPF não existe
        SC-->>UI: null
        UI-->>V: exibirFormularioIdentificacao()
    end

    V->>UI: preencherFormularioIdentificacao(dados)
    UI->>SV: validarFormularioIdentificacao(dados)
    alt Dados inválidos
        SV-->>UI: false com lista de erros
        UI-->>V: exibirErrosFormulario(erros)
    else Dados válidos
        SV-->>UI: true
        UI->>SC: criarCandidato(dados)
        SC-->>UI: confirmação
        
        alt Candidato é CNPJ
            UI-->>V: exibirTelaCertidoesRepresentante()
            V->>UI: anexarCertidoes(certidoes)
            V->>UI: preencherDadosRepresentante(dadosRepresentante)
            UI->>SV: validarCertidoes(certidoes)
            UI->>SV: validarDadosRepresentante(dadosRepresentante)
            SV-->>UI: true
            UI->>SC: atualizarCandidatoComCertidoes(certidoes, dadosRepresentante)
            SC-->>UI: confirmação
        end
        
        UI-->>V: exibirFormularioPerfil()
    end

    V->>UI: preencherFormularioPerfil(habilidades, interesses)
    UI->>SV: validarFormularioPerfil(dados)
    alt Dados inválidos
        SV-->>UI: false com lista de erros
        UI-->>V: exibirErrosFormulario(erros)
    else Dados válidos
        SV-->>UI: true
        UI->>SC: atualizarCandidato(perfil)
        SC-->>UI: confirmação
        UI->>ST: obterTermoCompromisso()
        ST-->>UI: TermoCompromisso
        UI-->>V: exibirTermoCompromisso(termo)
    end

    alt Aceita Termo
        V->>UI: aceitarTermoCompromisso()
        UI->>ST: registrarAceite(idCandidato, true)
        ST-->>UI: confirmação

        ST->>CIT: obterItensDoTermo(idTermo)
        CIT-->>ST: listaDeItens

        loop para cada item em listaDeItens
            CIT->>IT: registrarAceiteItem(item)
            IT-->>CIT: confirmação
        end

        UI->>SA: atualizarStatus(idCandidato, "Aguardando Validação")
        SA-->>UI: confirmação
        
        UI->>SE: enviarEmailValidacao(email)
        SE->>SE: gerarTokenValidacao()
        SE-->>UI: confirmação
        
        UI-->>V: exibirMensagemValidacaoEmail()

        Note over V, SA: Fluxo de Validação de Email
        V->>SE: clicarLinkValidacao(token)
        SE->>SE: validarToken(token)
        SE-->>SE: token válido
        SE->>SA: atualizarStatus(idCandidato, "Aguardando Aprovação")
        SA-->>SE: confirmação
        SE-->>V: exibirMensagemSucessoValidacao()
    else Não Aceita Termo
        V->>UI: rejeitarTermoCompromisso()
        UI->>ST: registrarAceite(idCandidato, false)
        ST-->>UI: confirmação
        
        UI->>SA: atualizarStatus(idCandidato, "Bloqueado")
        SA-->>UI: confirmação
        
        UI-->>V: exibirMensagemEncerramentoProcesso()
        UI-->>V: exibirTelaInicial()
    end
