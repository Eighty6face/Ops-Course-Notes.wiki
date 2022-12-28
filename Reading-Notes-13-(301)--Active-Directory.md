Alex Wise
12/29/2022

Active Directory is a directory service that is used to store and manage the data and resources of an organization. It is a central repository that stores information about all the objects in an organization, including users, computers, and other resources such as printers and servers. Active Directory is used to authenticate and authorize users and devices, and to provide access to resources on a network.

Active Directory is based on the Lightweight Directory Access Protocol (LDAP), a standard protocol for accessing directory services. It is typically used in Windows-based networks, but it can also be used in other operating systems. Active Directory allows administrators to manage the security and access control for resources on a network, and to automate many common tasks such as adding users and devices to the network, setting up user accounts, and configuring access to resources.

Active Directory is a powerful tool for managing large, complex networks. It allows administrators to easily manage users, resources, and access to those resources, and to maintain security and compliance on the network.

# AD is made up of a number of different directory services, including:

Active Directory Domain Services (AD DS) – the core Active Directory service used to manage users and resources.

Active Directory Lightweight Directory Services (AD LDS) – a low-overhead version of AD DS for directory-enabled applications.

Active Directory Certificate Services (AD CS) – for issuing and managing digital security certificates.

Active Directory Federation Services (AD FS) – for sharing identity and access management information across organizations and enterprises.

Active Directory Rights Management Services (AD RMS) – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)

# Fundamental AD features and capabilities include:
A schema that defines the classes of objects and attributes contained in the directory.
 
A global catalog that contains detailed information about every object in the directory.

A query and index mechanism that allows users, administrators, and applications to efficiently find directory information.

A replication service that disseminates directory data across the network.

# Ad Data Structures

A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.
A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.
 
# AD Benefits
Security – Active Directory helps businesses improve security by controlling access to network resources.
Extensibility – companies can easily organize Active Directory data to align with their organizational structure and business needs.
Simplicity – administrators can centrally manage user identities and access privileges across the enterprise, helping businesses simplify management and reduce operations expenses.
Resiliency – Active Directory supports redundant components and data replication to enable high availability and business continuity.
 
# Cite
https://www.cyberark.com/what-is/active-directory/
