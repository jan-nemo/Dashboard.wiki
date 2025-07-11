# Dashboard sequence diagram: Sana as session server

Pros:
  - eliminates the need for a dedicated session-server and continuous uptime;
  - guarantees that only the specific Sana instance holding its private key can mint valid session tokens.

Cons:
  - each Sana instance must securely generate, store, and rotate its own key pair;
  - requires a Sana Gateway to distribute and cache public keys (session token can contain Sana url to baypass Sana Gateway);
  - services must fetch and cache the correct public key at runtime;
  - public keys can’t be preloaded at startup;
  - key rotation demands a mechanism to notify or invalidate stale keys so downstream services refresh them.

<br>

```mermaid
sequenceDiagram
  box rgba(255, 177, 177, 0.95) Sana
    participant SanaClient as Sana client  
    participant SanaServer as Sana server
    participant SanaDatabase as Sana database
  end
  participant IdentityServer as Identity server
  participant SanaGateway as Sana gateway
  box rgba(253, 245, 208, 0.95) Addon
    participant WidgetClient as Widget client
    participant WidgetServer as Widget server
  end
  participant DataLake as Data lake

  activate SanaClient
  rect rgba(255, 255, 255, 0.95)
    Note right of SanaClient: Get dashboard
    SanaClient ->>+ SanaServer: HTTP POST: /dashboard
    SanaServer ->>+ SanaDatabase: SQL
    SanaDatabase -->>- SanaServer: dashboard = { widgets: [{ id, url, scope, ... }] }
    loop for widget in dashboard.widgets
      rect rgba(251, 220, 97, 0.95)
        critical Create access token for Widget on behalf of Sana
          SanaServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { sanaClientId, sanaClientSecret, widget.scope }
          IdentityServer -->>- SanaServer: HTTP 200: accessToken = { ... }
        end
      end
      SanaServer ->> SanaServer: widget = { ...widget, accessToken }
    end
    rect rgba(247, 129, 255, 0.95)
      critical Create session token
        SanaServer ->> SanaServer: sessionToken = createJwt({ sana: { id, version, websiteId }, permissions }, sanaPrivateKey)
      end
    end
    SanaServer -->>- SanaClient: HTTP 200: dashboard = { dashboard.widgets, sessionToken }
  end
  rect rgba(255, 255, 255, 0.95)
    Note right of SanaClient: Render dashboard
    loop for widget in dashboard.widgets
      rect rgba(150, 255, 192, 0.95)
        critical Initialize widget
          SanaClient ->> WidgetClient: <iframe src="widget.url" />
          activate WidgetClient
          WidgetClient -->> SanaClient: dispatch({ type: "READY" })
          SanaClient ->> WidgetClient: dispatch({ type: "INIT", payload: { styles, dashboard.sessionToken, widget.accessToken } })
          WidgetClient ->> WidgetClient: context = { styles, sessionToken, accessToken }
          WidgetClient ->> WidgetClient: <link rel="stylesheet" href="context.styles">
        end
      end
      rect rgba(150, 255, 192, 0.95)
        critical Widget gets and renders data
          WidgetClient ->>+ WidgetServer: HTTP GET: /widget-data <br> Authorization: Bearer context.accessToken <br> X-Session: Bearer context.sessionToken
          rect rgba(215, 251, 97, 0.95)
            critical Validate access token 
              WidgetServer ->> WidgetServer: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
              opt validationResult is Failed
                WidgetServer -->> WidgetClient: HTTP 401
              end
            end
          end
          rect rgba(251, 220, 97, 0.95)
            critical Create access token for DataLake on behalf of Widget
              WidgetServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { addonClientId, addonClientSecret, DataLakeScope }
              IdentityServer -->>- WidgetServer: HTTP 200: accessToken = { ... }
            end
          end
          WidgetServer ->>+ DataLake:HTTP GET: www.data-lake.sana-commerce.com/data <br> Authorization: Bearer accessToken <br> X-Session: Bearer request.Headers["X-Session"]
          rect rgba(215, 251, 97, 0.95)
            critical Validate access token 
              DataLake ->> DataLake: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
              opt validationResult is Failed
                DataLake -->> WidgetServer: HTTP 401
              end
            end
          end
          rect rgba(105, 250, 255, 0.95)
            critical Validate session token
              rect rgba(251, 220, 97, 0.95)
                critical Create access token for SanaGateway on behalf of DataLake
                  DataLake ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { DataLakeClientId, DataLakeClientSecret, sanaGatewayScope }
                  IdentityServer -->>- DataLake: HTTP 200: accessToken = { ... }
                end
              end
              critical Get Sana public key
                DataLake ->>+ SanaGateway: HTTP GET: www.sana.sana-commerce.com/session-token/public-key <br> Authorization: Bearer accessToken <br> X-Sana-ID: Bearer request.Headers["X-Session"].sana.id
                rect rgba(215, 251, 97, 0.95)
                  critical Validate access token 
                    SanaGateway ->> SanaGateway: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
                    opt validationResult is Failed
                      SanaGateway -->> DataLake: HTTP 401
                    end
                  end
                end
                SanaGateway ->> SanaGateway: sanaUrl = getSanaUrl(request.Headers["X-Sana-ID"])
                SanaGateway ->>+ SanaServer: HTTP GET: :sanaUrl/session-token/public-key <br> Authorization: Bearer request.Headers["Authorization"]
                rect rgba(215, 251, 97, 0.95)
                  critical Validate access token 
                    SanaServer ->> SanaServer: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
                    opt validationResult is Failed
                      SanaServer -->> SanaGateway: HTTP 401
                    end
                  end
                end
                SanaServer -->>- SanaGateway: HTTP 200: sanaSessionPublicKey
                SanaGateway -->>- DataLake: HTTP 200: sanaSessionPublicKey 
              end
              DataLake ->> DataLake: validationResult = validateSessionToken(request.Headers["X-Session"], sanaSessionPublicKey)
              opt validationResult is Failed
                DataLake -->> WidgetServer: HTTP 401
              end
            end
          end
          DataLake ->> DataLake: data = fetchData(request)
          DataLake -->>- WidgetServer: HTTP 200: data = { ... }
          WidgetServer -->>- WidgetClient: HTTP 200: data = { ... }
          WidgetClient ->> WidgetClient: renderData(data)
        end
      end
      rect rgba(150, 255, 192, 0.95)
        critical Refresh access token
          loop wait untill widget.accessToken is about to expire
            SanaClient ->>+ SanaServer: HTTP POST: /widgets/:widgetId/refresh-access-token
            SanaServer ->>+ SanaDatabase: SQL
            SanaDatabase -->>- SanaServer: widget = { scope }
            rect rgba(251, 220, 97, 0.95)
              critical Create access token for Widget on behalf of Sana
                SanaServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { sanaClientId, sanaClientSecret, widget.scope }
                IdentityServer -->>- SanaServer: HTTP 200: accessToken = { ... }
              end
            end
            SanaServer -->>- SanaClient: HTTP 200: accessToken
            SanaClient ->> WidgetClient: dispatch({ type: "REFRESH_ACCESS_TOKEN", payload: { accessToken } })
            WidgetClient ->> WidgetClient: context = { ...context, accessToken }
          end
        end
      end
      rect rgba(150, 255, 192, 0.95)
        critical Refresh session token
          loop wait untill widget.sessionToken is about to expire
            SanaClient ->>+ SanaServer: HTTP POST: /widgets/refresh-session-token
            rect rgba(247, 129, 255, 0.95)
              critical Create session token
                SanaServer ->> SanaServer: sessionToken = createJwt({ sana: { id, version, websiteId }, permissions }, sanaPrivateKey)
              end
            end
            SanaServer -->>- SanaClient: HTTP 200: sessionToken
            SanaClient ->> WidgetClient: dispatch({ type: "REFRESH_SESSION_TOKEN", payload: { sessionToken } })
            WidgetClient ->> WidgetClient: context = { ...context, sessionToken }
          end
        end
      end
      deactivate WidgetClient
    end
  end
  deactivate SanaClient
```

# Dashboard sequence diagram: Sana and separate session server

Pros:
  - no Sana Gateway needed in the MVP;
  - clear separation of concerns (similar to the Identity Server pattern);
  - only one key pair to manage—easier to generate, store, and rotate;
  - lightweight;
  - session server’s public key can be preloaded at service startup.

Cons:
  - session server must be highly available and constantly online;
  - requires its own ACL to ensure only authorized Sana instances can request session tokens.

<br>

```mermaid
sequenceDiagram
  box rgba(255, 177, 177, 0.95) Sana
    participant SanaClient as Sana client  
    participant SanaServer as Sana server
    participant SanaDatabase as Sana database
  end
  participant IdentityServer as Identity server
  participant SessionServer as Session server
  box rgba(253, 245, 208, 0.95) Addon
    participant WidgetClient as Widget client
    participant WidgetServer as Widget server
  end
  participant DataLake as Data lake

  activate SanaClient
  rect rgba(255, 255, 255, 0.95)
    Note right of SanaClient: Get dashboard
    SanaClient ->>+ SanaServer: HTTP POST: /dashboard
    SanaServer ->>+ SanaDatabase: SQL
    SanaDatabase -->>- SanaServer: dashboard = { widgets: [{ id, url, scope, ... }] }
    loop for widget in dashboard.widgets
      rect rgba(251, 220, 97, 0.95)
        critical Create access token for Widget on behalf of Sana
          SanaServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { sanaClientId, sanaClientSecret, widget.scope }
          IdentityServer -->>- SanaServer: HTTP 200: accessToken = { ... }
        end
      end
      SanaServer ->> SanaServer: widget = { ...widget, accessToken }
    end
    rect rgba(247, 129, 255, 0.95)
      critical Create session token
        rect rgba(251, 220, 97, 0.95)
          critical Create access token for SessionServer on behalf of Sana
            SanaServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { sanaClientId, sanaClientSecret, sessionServerScope }
            IdentityServer -->>- SanaServer: HTTP 200: accessToken = { ... }
          end
        end
        SanaServer ->>+ SessionServer: HTTP POST: www.session-server.sana-commerce.com/session-token <br> { sana: { version, websiteId }, permissions } <br> Authorization: Bearer accessToken 
        rect rgba(215, 251, 97, 0.95)
          critical Validate access token 
            SessionServer ->> SessionServer: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
            opt validationResult is Failed
              SessionServer -->> SanaServer: HTTP 401
            end
          end
        end
        opt request.Headers["Authorization"].azp is not Sana
            SessionServer -->> SanaServer: HTTP 401
        end
        SessionServer -->>- SanaServer: HTTP 200: sessionToken = { sana: { id, version, websiteId }, permissions }
      end
    end
    SanaServer -->>- SanaClient: HTTP 200: dashboard = { dashboard.widgets, sessionToken }
  end
  rect rgba(255, 255, 255, 0.95)
    Note right of SanaClient: Render dashboard
    loop for widget in dashboard.widgets
      rect rgba(150, 255, 192, 0.95)
        critical Initialize widget
          SanaClient ->> WidgetClient: <iframe src="widget.url" />
          activate WidgetClient
          WidgetClient -->> SanaClient: dispatch({ type: "READY" })
          SanaClient ->> WidgetClient: dispatch({ type: "INIT", payload: { styles, dashboard.sessionToken, widget.accessToken } })
          WidgetClient ->> WidgetClient: context = { styles, sessionToken, accessToken }
          WidgetClient ->> WidgetClient: <link rel="stylesheet" href="context.styles">
        end
      end
      rect rgba(150, 255, 192, 0.95)
        critical Widget gets and renders data
          WidgetClient ->>+ WidgetServer: HTTP GET: /widget-data <br> Authorization: Bearer context.accessToken <br> X-Session: Bearer context.sessionToken
          rect rgba(215, 251, 97, 0.95)
            critical Validate access token 
              WidgetServer ->> WidgetServer: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
              opt validationResult is Failed
                WidgetServer -->> WidgetClient: HTTP 401
              end
            end
          end
          rect rgba(251, 220, 97, 0.95)
            critical Create access token for DataLake on behalf of Widget
              WidgetServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { addonClientId, addonClientSecret, DataLakeScope }
              IdentityServer -->>- WidgetServer: HTTP 200: accessToken = { ... }
            end
          end
          WidgetServer ->>+ DataLake:HTTP GET: www.data-lake.sana-commerce.com/data <br> Authorization: Bearer accessToken <br> X-Session: Bearer request.Headers["X-Session"]
          rect rgba(215, 251, 97, 0.95)
            critical Validate access token 
              DataLake ->> DataLake: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
              opt validationResult is Failed
                DataLake -->> WidgetServer: HTTP 401
              end
            end
          end
          rect rgba(105, 250, 255, 0.95)
            critical Validate session token
              DataLake ->> DataLake: validationResult = validateSessionToken(request.Headers["X-Session"], sessionServerPublicKey)
              opt validationResult is Failed
                DataLake -->> WidgetServer: HTTP 401
              end
            end
          end
          DataLake ->> DataLake: data = fetchData(request)
          DataLake -->>- WidgetServer: HTTP 200: data = { ... }
          WidgetServer -->>- WidgetClient: HTTP 200: data = { ... }
          WidgetClient ->> WidgetClient: renderData(data)
        end
      end
      rect rgba(150, 255, 192, 0.95)
        critical Refresh access token
          loop wait untill widget.accessToken is about to expire
            SanaClient ->>+ SanaServer: HTTP POST: /widgets/:widgetId/refresh-access-token
            SanaServer ->>+ SanaDatabase: SQL
            SanaDatabase -->>- SanaServer: widget = { scope }
            rect rgba(251, 220, 97, 0.95)
              critical Create access token for Widget on behalf of Sana
                SanaServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { sanaClientId, sanaClientSecret, widget.scope }
                IdentityServer -->>- SanaServer: HTTP 200: accessToken = { ... }
              end
            end
            SanaServer -->>- SanaClient: HTTP 200: accessToken
            SanaClient ->> WidgetClient: dispatch({ type: "REFRESH_ACCESS_TOKEN", payload: { accessToken } })
            WidgetClient ->> WidgetClient: context = { ...context, accessToken }
          end
        end
      end
      rect rgba(150, 255, 192, 0.95)
        critical Refresh session token
          loop wait untill widget.sessionToken is about to expire
            SanaClient ->>+ SanaServer: HTTP POST: /widgets/refresh-session-token
            rect rgba(247, 129, 255, 0.95)
              critical Create session token
                rect rgba(251, 220, 97, 0.95)
                  critical Create access token for SessionServer on behalf of Sana
                    SanaServer ->>+ IdentityServer: HTTP POST: www.identity-server.sana-commerce.com/oauth2/access-token <br> { sanaClientId, sanaClientSecret, sessionServerScope }
                    IdentityServer -->>- SanaServer: HTTP 200: accessToken = { ... }
                  end
                end
                SanaServer ->>+ SessionServer: HTTP POST: www.session-server.sana-commerce.com/session-token <br> { sana: { version, websiteId }, permissions } <br> Authorization: Bearer accessToken 
                rect rgba(215, 251, 97, 0.95)
                  critical Validate access token 
                    SessionServer ->> SessionServer: validationResult = validateAccessToken(request.Headers["Authorization"], identityServerPublicKey)
                    opt validationResult is Failed
                      SessionServer -->> SanaServer: HTTP 401
                    end
                  end
                end
                opt request.Headers["Authorization"].azp is not Sana
                    SessionServer -->> SanaServer: HTTP 401
                end
                SessionServer -->>- SanaServer: HTTP 200: sessionToken = { sana: { id, version, websiteId }, permissions }
              end
            end
            SanaServer -->>- SanaClient: HTTP 200: sessionToken
            SanaClient ->> WidgetClient: dispatch({ type: "REFRESH_SESSION_TOKEN", payload: { sessionToken } })
            WidgetClient ->> WidgetClient: context = { ...context, sessionToken }
          end
        end
      end
      deactivate WidgetClient
    end
  end
  deactivate SanaClient
```

# Questions remains.

- How do we prevent widgets from minting tokens for internal services (e.g., MessageCenter)?
  - Possible solution: 
    - Create a dedicated Azure AD tenant for all add-on–related services. This separation ensures add-on clients can only request tokens within their own boundary.
    - Maintain an access-control list on each service. For example, the Session Server would only accept token-creation requests from authorized Sana installation client IDs.
- Azure AD’s client-credentials flow doesn’t support custom claims.
  - Workaround: issue our own session tokens that include installationId, userId, permissions, etc.
  - We still need a lookup (e.g., in a database) to identify whether a given clientId represents a Sana core instance, an add-on, MessageCenter, or another service.
- Does using Azure AD’s /.default scope introduce vendor lock-in (relying on /.default ties us to Azure AD’s scope semantics)?