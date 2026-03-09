# Relatório de Análise SonarQube — ArquitetoMovel_customer-services

**Data:** 08 de março de 2026
**Quality Gate:** NONE (Quality Gate não configurado para este projeto)

---

## Resumo de Métricas

| Métrica                   | Valor  |
|---------------------------|--------|
| Linhas de Código (ncloc)  | 2.140  |
| Complexidade Ciclomática  | 185    |
| Cobertura                 | N/A    |
| Duplicações               | 1,1%   |
| Issues totais             | 36     |
| Bugs                      | 0      |
| Vulnerabilidades          | 6      |
| Code Smells               | 30     |
| Security Hotspots         | 6      |
| Rating de Confiabilidade  | A      |
| Rating de Segurança       | E      |
| Rating de Manutenibilidade| A      |

---

## Issues por Severidade

### 🔴 BLOCKER (8 issues)

---

#### Regra: `csharpsquid:S2068` — Credenciais não devem ser inseridas no código-fonte

**Tipo:** Vulnerabilidade  
**Descrição:** Credenciais hard-coded no código-fonte ou binários facilitam a extração de informações sensíveis por atacantes. Esta regra identifica senhas, tokens e URIs com credenciais embutidas em strings de conexão e variáveis com nomes que correspondem a padrões de senhas.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementApp/appsettings.json` | 9 | `"password"` detected here, make sure this is not a hard-coded credential. |
| 2 | `CustomerManagementService/src/CustomerManagementApp/appsettings.json` | 10 | Review this hard-coded URI, which may contain a credential. |
| 3 | `CustomerManagementService/src/CustomerManagementInfra/Database/UserTicketDbContextFactory.cs` | 11 | `"password"` detected here, make sure this is not a hard-coded credential. |
| 4 | `NotificationService/src/NotificationService.Api/appsettings.json` | 9 | `"password"` detected here, make sure this is not a hard-coded credential. |
| 5 | `NotificationService/src/NotificationService.Infrastructure/Persistence/NotificationDbContextFactory.cs` | 11 | `"password"` detected here, make sure this is not a hard-coded credential. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
string password = "Admin123";
string url = "scheme://user:Admin123@domain.com";

// ✅ Conforme
string password = GetEncryptedPassword();
// Ou via variável de ambiente / secrets manager:
string password = Environment.GetEnvironmentVariable("DB_PASSWORD");
string url = $"scheme://{username}:{password}@domain.com";
```

Credenciais devem ser armazenadas em variáveis de ambiente, gerenciadores de secrets (Azure Key Vault, AWS Secrets Manager, etc.) ou em arquivos de configuração **não versionados** (ex: `appsettings.Development.json` adicionado ao `.gitignore`).

---

#### Regra: `secrets:S6703` — Senhas de banco de dados não devem ser expostas

**Tipo:** Vulnerabilidade  
**Descrição:** Vazamentos de segredos ocorrem frequentemente quando dados sensíveis de autenticação são armazenados junto ao código-fonte. O código fonte é implantado em múltiplos ativos (repositórios, servidores), expondo os segredos a audiências não intencionais.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `NotificationService/.idea/.idea.NotificationService/.idea/dataSources.xml` | 9 | Make sure this database password gets changed and removed from the code. |

**Como corrigir:**

1. **Revogar o segredo** imediatamente e trocar a senha do banco de dados.
2. **Remover** o arquivo `dataSources.xml` do versionamento ou adicionar ao `.gitignore`.
3. Utilizar um **cofre de segredos** (Secret Vault) para gerar e armazenar a nova credencial.

```csharp
// ❌ Não-conforme
public static string ConnectionString = "server=db;uid=user;pwd=P@ssw0rd;database=Prod";

// ✅ Conforme
public static string ConnectionString = string.Format(
    "server=db;uid=user;pwd={0};database=Prod",
    Environment.GetEnvironmentVariable("DB_PASSWORD")
);
```

---

#### Regra: `csharpsquid:S2699` — Testes devem incluir asserções

**Tipo:** Code Smell  
**Descrição:** Métodos de teste sem asserções apenas verificam que o código não lança exceção, sem garantir nenhum comportamento. Isso aumenta a cobertura sem agregar valor real, gerando uma falsa sensação de segurança.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `NotificationService/tests/NotificationService.UnitTests/UnitTest1.cs` | 6 | Add at least one assertion to this test case. |
| 2 | `UserManagementService/tests/UserManagement.IntegrationTests/UnitTest1.cs` | 6 | Add at least one assertion to this test case. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
[TestMethod]
public void Add_SingleNumber_ReturnsSameNumber()
{
    var calculator = new StringCalculator();
    var actual = calculator.Add("0");
    // Sem asserção!
}

// ✅ Conforme
[TestMethod]
public void Add_SingleNumber_ReturnsSameNumber()
{
    var calculator = new StringCalculator();
    var actual = calculator.Add("0");
    Assert.AreEqual(0, actual); // Asserção presente
}
```

---

### 🟠 CRITICAL (2 issues)

---

#### Regra: `csharpsquid:S3776` — Complexidade Cognitiva excessiva

**Tipo:** Code Smell  
**Descrição:** Métodos com alta complexidade cognitiva são difíceis de entender, testar e manter. O limite recomendado é 15.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `NotificationService/src/NotificationService.Infrastructure/MessageBroker/RabbitMqMessageBroker.cs` | 23 | Refactor this method to reduce its Cognitive Complexity from 16 to the 15 allowed. |

**Como corrigir:**
- Extraia lógicas internas em métodos privados menores e com nomes descritivos.
- Substitua estruturas de controle aninhadas por early returns / guard clauses.
- Considere padrões como Strategy ou Chain of Responsibility para branches complexas.

---

#### Regra: `csharpsquid:S2696` — Membros de instância não devem escrever em campos `static`

**Tipo:** Code Smell  
**Descrição:** Atualizar um campo `static` a partir de um método de instância introduz problemas sérios: múltiplas instâncias e threads acessam e modificam o campo concorrentemente, causando race conditions e comportamento inesperado.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `UserManagementService/src/UserManagement.Application/Services/AttendanceTicketService.cs` | 25 | Remove this set, which updates a `static` field from an instance method. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
class AttendanceTicketService
{
    private static int _count = 0;

    public void Process()
    {
        _count++; // Noncompliant
    }
}

// ✅ Conforme — tornar o método ou campo não-estático, ou usar sincronização
class AttendanceTicketService
{
    private int _count = 0; // campo de instância

    public void Process()
    {
        _count++;
    }
}
```

---

### 🟡 MAJOR (20 issues)

---

#### Regra: `csharpsquid:S125` — Código comentado deve ser removido (5 ocorrências)

**Tipo:** Code Smell  
**Descrição:** Código comentado distrai o foco do código executado real, gera ruído e rapidamente fica desatualizado e inválido. Use o controle de versão para recuperar código antigo se necessário.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementApp/Service/CustomerService.cs` | 19 | Remove this commented out code. |
| 2 | `CustomerManagementService/src/CustomerManagementAppHost/Program.cs` | 4 | Remove this commented out code. |
| 3 | `CustomerManagementService/src/CustomerManagementAppHost/Program.cs` | 6 | Remove this commented out code. |
| 4 | `CustomerManagementService/src/ServiceDefaults/Extensions.cs` | 37 | Remove this commented out code. |
| 5 | `CustomerManagementService/src/ServiceDefaults/Extensions.cs` | 84 | Remove this commented out code. |

**Como corrigir:** Remova os blocos de código comentado. O histórico do Git preserva o código anterior caso seja necessário.

---

#### Regra: `csharpsquid:S3881` — Implementação de `IDisposable` deve seguir o padrão Dispose

**Tipo:** Code Smell  
**Descrição:** Implementar `IDisposable` incorretamente pode causar vazamentos de recursos. O padrão Dispose define um protocolo claro para liberação de recursos gerenciados e não gerenciados.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementInfra/Database/UnitOfWork.cs` | 7 | Fix this implementation of `IDisposable` to conform to the dispose pattern. |

**Como corrigir:** Implemente o padrão completo com o método protegido `Dispose(bool disposing)` e o destrutor (finalizer) se necessário.

---

#### Regra: `csharpsquid:S112` — Exceções reservadas não devem ser lançadas pelo código do usuário (2 ocorrências)

**Tipo:** Code Smell  
**Descrição:** Exceções como `NullReferenceException`, `IndexOutOfRangeException`, `OutOfMemoryException` são lançadas automaticamente pelo runtime. Lançá-las manualmente é confuso e pode mascarar erros reais.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementInfra/Database/UnitOfWork.cs` | 22 | `'System.NullReferenceException'` should not be thrown by user code. |
| 2 | `CustomerManagementService/src/CustomerManagementInfra/Database/UnitOfWork.cs` | 37 | `'System.NullReferenceException'` should not be thrown by user code. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
if (obj == null)
    throw new NullReferenceException("obj");

// ✅ Conforme
if (obj == null)
    throw new ArgumentNullException(nameof(obj));
```

---

#### Regra: `csharpsquid:S6966` — Método aguardável deve ser utilizado com `await` (3 ocorrências)

**Tipo:** Code Smell  
**Descrição:** Usar um método síncrono em vez de seu equivalente assíncrono dentro de um método `async` bloqueia a execução, degrada performance e reduz a escalabilidade da aplicação.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementApp/Program.cs` | 29 | Await `RunAsync` instead. |
| 2 | `NotificationService/src/NotificationService.Api/Program.cs` | 31 | Await `RunAsync` instead. |
| 3 | `UserManagementService/src/UserManagement.Api/Program.cs` | 54 | Await `RunAsync` instead. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
app.Run();

// ✅ Conforme
await app.RunAsync();
```

---

#### Regra: `csharpsquid:S3928` — Nomes de parâmetros em `ArgumentException` devem corresponder a parâmetros existentes

**Tipo:** Code Smell  
**Descrição:** Construtores de `ArgumentException`, `ArgumentNullException` e `ArgumentOutOfRangeException` exigem um nome de parâmetro válido. Usar o construtor sem parâmetros ou fornecer um nome que não existe gera mensagens de erro ambíguas.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementDomain/Entity/UserTicket.cs` | 30 | Use a constructor overloads that allows a more meaningful exception message to be provided. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
throw new ArgumentException(); // sem mensagem nem nome de parâmetro

// ✅ Conforme
throw new ArgumentException("Mensagem descritiva", nameof(parametro));
// ou
throw new ArgumentNullException(nameof(parametro));
```

---

#### Regra: `csharpsquid:S6960` — Controllers com múltiplas responsabilidades devem ser divididos

**Tipo:** Code Smell  
**Descrição:** Um controller com múltiplas responsabilidades viola o Princípio da Responsabilidade Única (SRP). Isso dificulta manutenção, testes e evolução do código.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `UserManagementService/src/UserManagement.Api/Controllers/AttendanceController.cs` | 9 | This controller has multiple responsibilities and could be split into 2 smaller controllers. |

**Como corrigir:** Extraia os endpoints com responsabilidades distintas em controllers separados, cada um com uma única responsabilidade bem definida.

---

#### Regra: `csharpsquid:S2629` — Interpolação de strings não deve ser usada em templates de log

**Tipo:** Code Smell  
**Descrição:** Usar interpolação de strings (`$"..."`) em templates de log impede a otimização do logger (structured logging, log level filtering) e sempre executa a interpolação, mesmo quando o nível de log está desabilitado.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `NotificationService/src/NotificationService.Application/NotificationService.cs` | 36 | Don't use string interpolation in logging message templates. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
_logger.LogInformation($"Processando notificação para {userId}");

// ✅ Conforme
_logger.LogInformation("Processando notificação para {UserId}", userId);
```

---

#### Regra: `docker:S7021` — `WORKDIR` deve usar caminho absoluto (2 ocorrências)

**Tipo:** Code Smell  
**Descrição:** A instrução `WORKDIR` deve usar caminhos absolutos para evitar comportamentos inesperados decorrentes de mudanças de diretório em instruções anteriores.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `NotificationService/Dockerfile` | 17 | Use an absolute path instead of this relative path when defining the WORKDIR. |
| 2 | `UserManagementService/Dockerfile` | 16 | Use an absolute path instead of this relative path when defining the WORKDIR. |

**Como corrigir:**

```dockerfile
# ❌ Não-conforme
WORKDIR app

# ✅ Conforme
WORKDIR /app
```

---

#### Regra: `docker:S6570` — Variáveis em Dockerfile devem ser cercadas com aspas duplas (2 ocorrências)

**Tipo:** Code Smell  
**Descrição:** Sem aspas duplas, referências a variáveis sofrem word splitting e globbing, podendo causar comportamentos inesperados se a variável contiver espaços ou caracteres especiais.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `NotificationService/Dockerfile` | 22 | Surround this variable with double quotes; otherwise, it can lead to unexpected behavior. |
| 2 | `UserManagementService/Dockerfile` | 21 | Surround this variable with double quotes; otherwise, it can lead to unexpected behavior. |

**Como corrigir:**

```dockerfile
# ❌ Não-conforme
RUN echo $APP_NAME

# ✅ Conforme
RUN echo "$APP_NAME"
```

---

#### Regra: `css:S7924` — Texto e fundo devem ter contraste suficiente (2 ocorrências)

**Tipo:** Code Smell (Acessibilidade)  
**Descrição:** Contraste insuficiente torna o texto ilegível para usuários com deficiências visuais. O padrão WCAG AA exige razão mínima de 4,5:1 para texto normal e 3:1 para texto grande.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `UserManagementService/src/UserManagement.UI/Layout/NavMenu.razor.css` | 60 | Text does not meet the minimal contrast requirement with its background. |
| 2 | `UserManagementService/src/UserManagement.UI/Layout/NavMenu.razor.css` | 65 | Text does not meet the minimal contrast requirement with its background. |

**Como corrigir:**

```css
/* ❌ Não-conforme - razão de contraste insuficiente */
.nav-item { color: #777; background-color: #fff; }

/* ✅ Conforme - razão de contraste ≥ 4.5:1 */
.nav-item { color: #595959; background-color: #fff; }
```

Use o [Color Contrast Checker da WebAIM](https://webaim.org/resources/contrastchecker/) para validar combinações.

---

### 🔵 MINOR (6 issues)

---

#### Regra: `csharpsquid:S3260` — Records privados não derivados devem ser marcados como `sealed`

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementInfra/Broker/CustomerIntegrationBus.cs` | 15 | Private record classes which are not derived in the current assembly should be marked as `sealed`. |

**Como corrigir:** Adicione o modificador `sealed` ao tipo record que não é herdado: `private sealed record MinhaClasse { ... }`.

---

#### Regra: `csharpsquid:S2325` — Método deve ser estático quando possível

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementInfra/Database/UserTicketDbContextFactory.cs` | 8 | Make `CreateDbContext` a static method. |

**Como corrigir:** Adicione o modificador `static` ao método `CreateDbContext`, pois ele não utiliza membros de instância.

---

#### Regra: `csharpsquid:S1192` — Literais de string não devem ser duplicados (3 ocorrências)

**Tipo:** Code Smell  
**Descrição:** Literais de string duplicados tornam o processo de refatoração complexo e propenso a erros, pois qualquer alteração deve ser propagada em todas as ocorrências.

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `CustomerManagementService/src/CustomerManagementInfra/Migrations/20241127155959_InitialCreate.cs` | 23 | Define a constant instead of using this literal `'timestamp with time zone'` 4 times. |
| 2 | `CustomerManagementService/src/CustomerManagementInfra/Migrations/20241202000212_migratonV2.cs` | 16 | Define a constant instead of using this literal `'UserTickets'` 6 times. |
| 3 | `CustomerManagementService/src/CustomerManagementInfra/Migrations/20241202000212_migratonV2.cs` | 17 | Define a constant instead of using this literal `'timestamp with time zone'` 12 times. |

**Como corrigir:**

```csharp
// ❌ Não-conforme
migrationBuilder.AddColumn<DateTime>("timestamp with time zone");
migrationBuilder.AddColumn<DateTime>("timestamp with time zone");

// ✅ Conforme
private const string TimestampType = "timestamp with time zone";
migrationBuilder.AddColumn<DateTime>(TimestampType);
migrationBuilder.AddColumn<DateTime>(TimestampType);
```

---

#### Regra: `csharpsquid:S1075` — URIs não devem ser hardcoded

| # | Arquivo | Linha | Mensagem |
|---|---------|-------|----------|
| 1 | `UserManagementService/src/UserManagement.UI/Program.cs` | 9 | Refactor your code not to use hardcoded absolute paths or URIs. |

**Como corrigir:** Mova URIs/caminhos para configuração (`appsettings.json`, variáveis de ambiente) e acesse via `IConfiguration`.

---

## Security Hotspots

> Os hotspots abaixo estão com status **TO_REVIEW** (pendentes de revisão manual pela equipe).

| # | Arquivo | Linha | Probabilidade | Categoria | Mensagem |
|---|---------|-------|---------------|-----------|----------|
| 1 | `NotificationService/Dockerfile` | 16 | MEDIUM | Permissão | Copying recursively might inadvertently add sensitive data to the container. Make sure it is safe here. |
| 2 | `UserManagementService/Dockerfile` | 15 | MEDIUM | Permissão | Copying recursively might inadvertently add sensitive data to the container. Make sure it is safe here. |
| 3 | `NotificationService/Dockerfile` | 24 | MEDIUM | Permissão | This image might run with "root" as the default user. Make sure it is safe here. |
| 4 | `UserManagementService/Dockerfile` | 23 | MEDIUM | Permissão | This image might run with "root" as the default user. Make sure it is safe here. |
| 5 | `NotificationService/Dockerfile` | 26 | MEDIUM | Permissão | Make sure granting write access to others is safe here. |
| 6 | `UserManagementService/src/UserManagement.Api/Program.cs` | 18 | LOW | Configuração Insegura | Make sure this permissive CORS policy is safe here. |

### Orientações para os Hotspots:

- **COPY recursivo (docker:S6470):** Revise o contexto de build do Docker para garantir que apenas arquivos necessários sejam copiados. Utilize `.dockerignore` para excluir arquivos sensíveis (`.env`, `appsettings.*.json`, `*.pfx`, etc.).
- **Usuário root (docker:S6471):** Adicione ao Dockerfile a criação de um usuário não-root e use a instrução `USER` para trocar de contexto antes do `ENTRYPOINT`:
  ```dockerfile
  RUN addgroup --system appgroup && adduser --system appuser --ingroup appgroup
  USER appuser
  ```
- **Permissões de escrita para outros (docker:S2612):** Evite permissões `chmod o+w`. Use permissões mínimas necessárias.
- **CORS permissivo (csharpsquid:S5122):** Restrinja as origens permitidas no CORS. Evite `AllowAnyOrigin()` em produção:
  ```csharp
  // ❌ Não-conforme
  policy.AllowAnyOrigin();

  // ✅ Conforme
  policy.WithOrigins("https://meudominio.com");
  ```

---

## Conclusão

### Resumo Executivo

O projeto `ArquitetoMovel_customer-services` apresenta **36 issues** e **6 security hotspots** distribuídos em múltiplos serviços (.NET C#, Docker, CSS). O Quality Gate **não está configurado**, o que significa que não há uma barreira automática de qualidade no pipeline de CI/CD.

### Problemas Críticos (Ação Imediata Necessária)

| Prioridade | Problema | Impacto |
|------------|----------|---------|
| 🔴 URGENTE | **Credenciais hard-coded** (6 ocorrências em `appsettings.json`, factories e `dataSources.xml`) | Exposição de credenciais de banco de dados em repositório público/privado — risco crítico de segurança |
| 🔴 URGENTE | **Arquivo `.idea/dataSources.xml` versionado** com senha real | Arquivo de IDE com credencial de banco deve ser adicionado ao `.gitignore` imediatamente e a senha deve ser trocada |
| 🟠 ALTO | **Testes sem asserções** (2 arquivos) | Cobertura enganosa — os testes não validam nenhum comportamento |
| 🟠 ALTO | **Race condition potencial** em `AttendanceTicketService` | Campo `static` modificado por método de instância pode causar comportamento imprevisível em ambiente concorrente |

### Áreas Mais Afetadas

| Serviço | Issues | Principais Problemas |
| --------- | -------- | ---------------------- |
| `CustomerManagementService` | ~18 | Credenciais hard-coded, código comentado, `IDisposable` incorreto, exceções reservadas, literais duplicados |
| `NotificationService` | ~11 | Credenciais hard-coded, Docker mal configurado, complexidade cognitiva, log com interpolação, teste sem asserção |
| `UserManagementService` | ~7 | CORS inseguro, controller com múltiplas responsabilidades, campo estático em instância, Docker mal configurado, contraste de acessibilidade |

### Recomendações por Prioridade

1. **Imediato:** Rotacionar todas as credenciais expostas, adicionar `dataSources.xml`, `appsettings.json` de desenvolvimento ao `.gitignore`, e migrar para variáveis de ambiente ou Azure Key Vault.
2. **Curto prazo:** Corrigir os testes sem asserções, o campo estático em `AttendanceTicketService`, e a implementação de `IDisposable` em `UnitOfWork`.
3. **Médio prazo:** Revisar os security hotspots de Docker (usuário root, COPY recursivo, CORS), corrigir o uso de `await` nos `Program.cs`, e separar responsabilidades no `AttendanceController`.
4. **Configurar Quality Gate** no SonarQube para bloquear merges com issues BLOCKER/CRITICAL automaticamente no pipeline de CI/CD.
