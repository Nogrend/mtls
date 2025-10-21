# mTLS (Mutual TLS) Implementation

This project demonstrates mutual TLS authentication between a Spring Boot client and server application.

## Overview

The client periodically calls the server over HTTPS, with both parties authenticating each other using certificates signed by a common Certificate Authority (CA).

## Project Structure

```
mtls/
├── certs/                          # Certificate and keystore files
│   ├── ca-keystore.p12            # CA certificate and private key
│   ├── ca.crt                      # CA certificate (public)
│   ├── server-keystore.p12        # Server certificate and private key
│   ├── server-truststore.p12      # Server truststore (contains CA cert)
│   ├── client-keystore.p12        # Client certificate and private key
│   └── client-truststore.p12      # Client truststore (contains CA cert)
├── server/                         # Spring Boot server application
└── client/                         # Spring Boot client application
```

## Setup Steps

### 1. Generate Certificates and Keystores

All certificates use the password `changeit` for simplicity.

```bash
# Create certs directory
mkdir -p certs && cd certs

# Generate CA certificate
keytool -genkeypair -alias ca -keyalg RSA -keysize 2048 -storetype PKCS12 \
  -keystore ca-keystore.p12 -validity 3650 -storepass changeit -keypass changeit \
  -dname "CN=MyCA,OU=CA,O=MyOrg,L=City,ST=State,C=US" \
  -ext BasicConstraints:critical=ca:true

# Export CA certificate
keytool -exportcert -alias ca -keystore ca-keystore.p12 -storepass changeit \
  -file ca.crt -rfc

# Generate server certificate
keytool -genkeypair -alias server -keyalg RSA -keysize 2048 -storetype PKCS12 \
  -keystore server-keystore.p12 -validity 3650 -storepass changeit -keypass changeit \
  -dname "CN=localhost,OU=Server,O=MyOrg,L=City,ST=State,C=US" \
  -ext SAN=dns:localhost,ip:127.0.0.1

# Create server certificate signing request
keytool -certreq -alias server -keystore server-keystore.p12 -storepass changeit \
  -file server.csr

# Sign server certificate with CA
keytool -gencert -alias ca -keystore ca-keystore.p12 -storepass changeit \
  -infile server.csr -outfile server.crt -validity 3650 \
  -ext SAN=dns:localhost,ip:127.0.0.1

# Import CA and signed server certificate into server keystore
keytool -importcert -alias ca -keystore server-keystore.p12 -storepass changeit \
  -file ca.crt -noprompt
keytool -importcert -alias server -keystore server-keystore.p12 -storepass changeit \
  -file server.crt -noprompt

# Generate client certificate
keytool -genkeypair -alias client -keyalg RSA -keysize 2048 -storetype PKCS12 \
  -keystore client-keystore.p12 -validity 3650 -storepass changeit -keypass changeit \
  -dname "CN=client,OU=Client,O=MyOrg,L=City,ST=State,C=US"

# Create client certificate signing request
keytool -certreq -alias client -keystore client-keystore.p12 -storepass changeit \
  -file client.csr

# Sign client certificate with CA
keytool -gencert -alias ca -keystore ca-keystore.p12 -storepass changeit \
  -infile client.csr -outfile client.crt -validity 3650

# Import CA and signed client certificate into client keystore
keytool -importcert -alias ca -keystore client-keystore.p12 -storepass changeit \
  -file ca.crt -noprompt
keytool -importcert -alias client -keystore client-keystore.p12 -storepass changeit \
  -file client.crt -noprompt

# Create truststores for both server and client
keytool -importcert -alias ca -keystore server-truststore.p12 -storetype PKCS12 \
  -storepass changeit -file ca.crt -noprompt
keytool -importcert -alias ca -keystore client-truststore.p12 -storetype PKCS12 \
  -storepass changeit -file ca.crt -noprompt

# Copy keystores to application resources
cp server-keystore.p12 ../server/src/main/resources/
cp server-truststore.p12 ../server/src/main/resources/
cp client-keystore.p12 ../client/src/main/resources/
cp client-truststore.p12 ../client/src/main/resources/
```

### 2. Server Configuration

**File: `server/src/main/resources/application.yml`**

```yaml
spring:
  application:
    name: server
server:
  servlet:
    context-path: /server
  port: 8443
  ssl:
    enabled: true
    key-store: classpath:server-keystore.p12
    key-store-password: changeit
    key-store-type: PKCS12
    key-alias: server
    trust-store: classpath:server-truststore.p12
    trust-store-password: changeit
    trust-store-type: PKCS12
    client-auth: need
```

Key configuration:
- `port: 8443` - HTTPS port
- `ssl.enabled: true` - Enable SSL/TLS
- `ssl.client-auth: need` - Require client certificate authentication

### 3. Client Configuration

**File: `client/src/main/resources/application.yml`**

```yaml
spring:
  application:
    name: client

server:
  url: https://localhost:8443/server

ssl:
  key-store: classpath:client-keystore.p12
  key-store-password: changeit
  key-store-type: PKCS12
  trust-store: classpath:client-truststore.p12
  trust-store-password: changeit
  trust-store-type: PKCS12
```

**File: `client/src/main/java/nogrend/client/RestClientConfig.java`**

This configuration class sets up the `RestClient` with SSL context for mTLS:

```java
@Configuration
public class RestClientConfig {

    @Value("${ssl.key-store}")
    private Resource keyStore;

    @Value("${ssl.key-store-password}")
    private String keyStorePassword;

    @Value("${ssl.trust-store}")
    private Resource trustStore;

    @Value("${ssl.trust-store-password}")
    private String trustStorePassword;

    @Bean
    public RestClient.Builder restClientBuilder() throws Exception {
        SSLContext sslContext = createSSLContext();

        SimpleClientHttpRequestFactory requestFactory = new SimpleClientHttpRequestFactory();
        requestFactory.setConnectTimeout(5000);
        requestFactory.setReadTimeout(5000);

        HttpsURLConnection.setDefaultSSLSocketFactory(sslContext.getSocketFactory());

        return RestClient.builder()
                .requestFactory(requestFactory);
    }

    private SSLContext createSSLContext() throws Exception {
        // Load keystore (client certificate)
        KeyStore ks = KeyStore.getInstance("PKCS12");
        try (InputStream is = keyStore.getInputStream()) {
            ks.load(is, keyStorePassword.toCharArray());
        }

        KeyManagerFactory kmf = KeyManagerFactory.getInstance(KeyManagerFactory.getDefaultAlgorithm());
        kmf.init(ks, keyStorePassword.toCharArray());

        // Load truststore (CA certificate)
        KeyStore ts = KeyStore.getInstance("PKCS12");
        try (InputStream is = trustStore.getInputStream()) {
            ts.load(is, trustStorePassword.toCharArray());
        }

        TrustManagerFactory tmf = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm());
        tmf.init(ts);

        // Create SSL context
        SSLContext sslContext = SSLContext.getInstance("TLS");
        sslContext.init(kmf.getKeyManagers(), tmf.getTrustManagers(), null);

        return sslContext;
    }
}
```

**File: `client/src/main/java/nogrend/client/ClientHandler.java`**

Update the server URL to use HTTPS:

```java
public String getFromServer() {
    var uri = "https://localhost:8443/server/hello";
    return restClient.get()
            .uri(uri)
            .retrieve()
            .body(String.class);
}
```

## Running the Applications

### Start the Server

```bash
cd server
./gradlew bootRun
```

The server will start on port 8443 with HTTPS enabled and client certificate authentication required.

### Start the Client

```bash
cd client
./gradlew bootRun
```

The client will start and make scheduled requests to the server every second.

## How It Works

1. **Certificate Authority (CA)**: A self-signed CA certificate is created to sign both server and client certificates
2. **Server Setup**:
   - Server has its own certificate and private key in `server-keystore.p12`
   - Server trusts clients signed by the CA via `server-truststore.p12`
   - Server requires client certificates (`client-auth: need`)
3. **Client Setup**:
   - Client has its own certificate and private key in `client-keystore.p12`
   - Client trusts the server signed by the CA via `client-truststore.p12`
   - Client presents its certificate during TLS handshake
4. **mTLS Handshake**:
   - Client connects to server
   - Server presents its certificate
   - Client verifies server certificate against its truststore
   - Server requests client certificate
   - Client presents its certificate
   - Server verifies client certificate against its truststore
   - Connection established

## Verification

When both applications are running, you should see:

**Server output:**
```
'Hello there!' was called 1 times.
'Hello there!' was called 2 times.
...
```

**Client output:**
```
Response from server: Hello there! 1
Response from server: Hello there! 2
...
```

This confirms that mutual TLS authentication is working correctly!

## Security Notes

- All certificates use the password `changeit` for demonstration purposes only
- In production, use strong passwords and store them securely (e.g., environment variables, secret management systems)
- Certificate validity is set to 10 years (3650 days) for convenience - adjust as needed for your use case
- Keep private keys secure and never commit them to version control
