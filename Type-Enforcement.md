The type enforcement (TE) is implemented as a security module. TE only checks resources, that have at least one type assigned. To be allowed to access a resource, a subject must carry the right to access the type (or one of the types) of the resource.

Every subject's access rights to types, are defined in an ACL-like structure, except, that it is attached to the subject rather than the resource.

Every right has two bits:
* Basic permission: prevents the TE from explicitly denying/revoking the permission to access. The permission still needs to be granted by DAC or another Access Controll system.
* Explicit grant: causes the TE to explicitly grant the permission to access.
