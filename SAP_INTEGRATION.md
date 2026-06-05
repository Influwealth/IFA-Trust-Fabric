# IFA Trust Fabric — SAP Integration

## Role in Sovereign Architecture

IFA Trust Fabric provides identity and trust layer services for the Sovereign Agent Protocol (SAP).

## Integration Points

### JWT Sovereign Identity
Tokens issued by IFA Trust Fabric carry the sovereign identity structure:
```json
{
  "sub": "<user-principal>",
  "role": "member|partner|sovereign|admin",
  "node_id": "<sap-node-id>",
  "capsule_grants": ["cap-wealthbridge-genesis", "cap-synapz-feed"],
  "iat": 1700000000,
  "exp": 1700003600
}
```

### SAP Headers
IFA issues `x-sap-node-id` values for registered service nodes.
Services must register with IFA before receiving a valid node ID.

### Role Hierarchy
```
member → partner → sovereign → admin
```

### Service Registration
POST /node/register with:
- `node_id`: unique service identifier
- `service_type`: deepflex|argus|wealthbridge|sovereign-mesh
- `public_key`: Ed25519 or Dilithium2 (PQC) public key

## Connected Services
- DeepFlex Supervisor: port 8000
- Argus Prime: port 7700
- WealthBridge OS: port 8001
- Sovereign Mesh: meshctl CLI
