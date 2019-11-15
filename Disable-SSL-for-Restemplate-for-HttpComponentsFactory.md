public void validateHttpComponentsFactory(String strUrl, String userName, String password){
	    HostnameVerifier nullHostnameVerifier = new HostnameVerifier() {
	        public boolean verify(String hostname, SSLSession session) {
	            return true;
	        }
	    };
	    UsernamePasswordCredentials credentials = new UsernamePasswordCredentials(userName, password);
	    CredentialsProvider credentialsProvider = new BasicCredentialsProvider();
	    credentialsProvider.setCredentials(
	            new AuthScope(AuthScope.ANY_HOST, AuthScope.ANY_PORT, AuthScope.ANY_REALM), credentials);

	    HttpClient client = HttpClientBuilder.create()
	            .setSSLHostnameVerifier(nullHostnameVerifier)
	            .setSSLContext(createContext(strUrl))
	            .setDefaultCredentialsProvider(credentialsProvider).build();
	    
	}

	private SSLContext createContext(String strUrl) {
	    TrustManager[] trustAllCerts = new TrustManager[] { new X509TrustManager() {
	        public java.security.cert.X509Certificate[] getAcceptedIssuers() {
	            return null;
	        }

	        public void checkClientTrusted(
	                java.security.cert.X509Certificate[] certs, String authType) {
	        }

	        public void checkServerTrusted(
	                java.security.cert.X509Certificate[] certs, String authType) {
	        }
	    } };

	    try {
	        SSLContext sc = SSLContext.getInstance("SSL");
	        sc.init(null, trustAllCerts, null);
	        SSLContext.setDefault(sc);
	        HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());
	        HttpsURLConnection.setDefaultHostnameVerifier(new HostnameVerifier() {
	            public boolean verify(String hostname, SSLSession session) {
	                    return true;
	                }
	            });
	        URL url = new URL(strUrl);
	        URLConnection con = url.openConnection();
	        Reader reader = new InputStreamReader(con.getInputStream());
	        while (true) {
	            int ch = reader.read();
	            if (ch==-1) {
	                break;
	            }
	           logger.info((char)ch);
	        }
	        return sc;

	    } catch (Exception e) {
	    }
	    return null;
	}