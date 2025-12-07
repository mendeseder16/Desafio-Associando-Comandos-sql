return descriptions.get(command, "Comando não reconhecido.")


print(sql_description("SELECT"))       # Saída: recupera dados de uma ou mais tabelas
print(sql_description("PRIMARY KEY"))  # Saída: identificador único para cada registro de uma tabela
print(sql_description("FOREIGN KEY"))  # Saída: define relacionamento entre tabelas via chave
print(sql_description("WHERE"))        # Saída: filtra registros com base em condições específicas
