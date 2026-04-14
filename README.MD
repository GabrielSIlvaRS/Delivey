Delivey

Requisitos Funcionais (o que o sistema faz)
1. O sistema deve permitir o cadastro de usuários
2. O sistema deve permitir login com e-mail e senha
3. O sistema deve permitir recuperação de senha
4. O istema deve permitir que o usuário edite seu perfil
5. O sistema deve mostrar uma lista de restaurantes
6. O sistema deve permitir buscar restaurantes pelo nome
7. O sistema deve filtrar restaurantes por categoria 
8. O sistema deve exibir o cardápio de cada restaurante
9. O sistema deve permitir adicionar produtos ao carrinho
10. O sistema deve permitir remover produtos do carrinho



 Requisitos Não Funcionais 

 Desempenho
1. O sistema deve carregar as páginas em até 3 segundos
2. O sistema deve suportar múltiplos usuários ao mesmo tempo
3. As buscas devem ser rápidas 

 Segurança
4. As senhas devem ser criptografadas
5. O sistema deve proteger os dados dos usuários
6. Deve haver autenticação segura
7. O sistema deve prevenir acessos não autorizados

 Disponibilidade
8. O sistema deve estar disponível 24 horas por dia
9. Deve ter no mínimo 99% de tempo online

 Usabilidade
10. O sistema deve ser fácil de usar
11. A interface deve ser simples e intuitiva
12. Deve funcionar bem em celular e computador

 Escalabilidade
13. O sistema deve suportar crescimento de usuários
14. Deve manter o desempenho mesmo com aumento de acessos

 Manutenção
15. O sistema deve ser fácil de atualizar
16. O código deve ser organizado
17. Deve permitir correções rápidas de erros

 Confiabilidade
18. O sistema não deve perder dados
19. Os pedidos devem ser registrados corretamente
20. Deve evitar falhas durante pagamentos

 Compatibilidade
21. Deve funcionar em Android e iOS

Testes Cadastro

Se o usuário consegue preencher os dados (nome, e-mail, senha)
Se o sistema aceita apenas dados válidos
Se o cadastro é realizado com sucesso
Se aparece mensagem de erro quando algo está errado

Inserir todos os dados corretamente -> deve cadastrar com sucesso
Inserir e-mail inválido -> deve mostrar erro
Deixar campos vazios -> deve pedir preenchimento
Usar senha muito curta -> deve recusar senha
Tentar cadastrar com e-mail já existente -> deve avisar sobre

Teste Movimento

Fazer um pedido -> Tem que ser enviado ao restaurante
Pedido confirmado -> status deve mudar para “em preparo”
Pedido pronto -> deve mudar para “saiu para entrega”
Entregador a caminho -> usuário deve conseguir acompanhar
Pedido entregue -> status deve mudar para “finalizado”