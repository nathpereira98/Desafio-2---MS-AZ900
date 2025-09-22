# Desafio-2---MS-AZ900
Desafio DIO - Criação e configuração de Máquinas Virtuais no Azure (AZ-900)

Este documento reúne resumos, anotações e dicas práticas sobre o uso da **plataforma Microsoft Azure** com foco em Máquinas Virtuais (VMs).  

## ☁️ Conceitos Iniciais
- O que é uma VM? 
  Uma máquina virtual é um recurso de computação que dispensa um computador físico, permitindo rodar sistemas operacionais e aplicações de forma isolada.  

- **Casos de uso**:  
  - Hospedagem de aplicações  
  - Desenvolvimento e testes  
  - Ambientes de treinamento/laboratório  
  - Backup e recuperação de desastres  

-------------------------------------------------------------------------------------------------------------------------

## Laboratório - Criação de VM
- Passo a Passo Realizado
1. Criar um grupo de recursos.  
2. Acessar Máquinas Virtuais > Criar.  
3. Escolher sistema operacional (ex.: Ubuntu ou Windows Server).  
4. Configurar usuário e senha/chave SSH.  
5. Ajustar tamanho da VM (CPU/RAM).  
6. Configurar regras de rede (NSG - portas de acesso).  
7. Revisar e criar.  

Acesso à VM
- Windows: conexão via RDP.
  
- Encerrar/desalocar a VM quando não estiver em uso.  
- Usar tags para organizar recursos no portal.  
- Se for usar SSH, sempre guardar a chave privada com segurança.  
