test001: Inserção de usuário e senha corretos.
entrada: admin, 12345.
retorno_esperado: Mensagem de acesso concedido.
resultado: Mensagem de erro sem travar o sistema.

test002: Inserção de usuário e senha incorretos.
entrada: teste, senha.
retorno_esperado: Mensagem de erro sem travar o sistema.
resultado: De acordo com o retorno esperado.

test003: Inserção de usuário correto e senha incorreto.
entrada: admin, senha.
retorno_esperado: Mensagem de erro sem travar o sistema.
resultado: De acordo com o retorno esperado.

test004: Inserção de usuário incorreto e senha correta.
entrada: usuário, 12345.
retorno_esperado: Mensagem de erro sem travar o sistema.
resultado: De acordo com o retorno esperado.
