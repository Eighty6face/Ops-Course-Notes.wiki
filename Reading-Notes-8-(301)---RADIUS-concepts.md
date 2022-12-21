Alex Wise
12/21/2022

# RADIUS concepts

.
RADIUS (Remote Authentication Dial-In User Service) is a networking protocol that provides centralized authentication, authorization, and accounting (AAA) management for users who connect and use a network service. RADIUS is often used by Internet Service Providers (ISPs) and enterprises to manage access to the Internet or internal networks.

Here are some key concepts related to RADIUS:

Client/server architecture: RADIUS operates in a client-server architecture, where RADIUS clients (e.g., routers, access points, VPN servers) send authentication and accounting requests to a RADIUS server.

User authentication: When a user attempts to access a network service, the RADIUS client sends an authentication request to the RADIUS server, which checks the user's credentials (e.g., username and password) against a database of valid users. If the credentials are valid, the RADIUS server sends an access-accept message to the client, allowing the user to access the service.

User authorization: In addition to authenticating users, RADIUS can also be used to authorize users to access specific network resources or services. For example, a RADIUS server might grant a user access to the Internet, but restrict access to certain websites or services.

Accounting: RADIUS can also be used to track and record users' activities on the network, including the amount of data transferred, the duration of the connection, and the resources accessed. This information can be used for billing purposes or for network monitoring and analysis.

Security: RADIUS uses encrypted passwords and supports various authentication methods, such as PAP (Password Authentication Protocol), CHAP (Challenge Handshake Authentication Protocol), and EAP (Extensible Authentication Protocol). This helps to secure the authentication process and protect against unauthorized access to the network.


Tips and hints to issues to authorization and information
	https://wiki.freeradius.org/guide/Concepts

