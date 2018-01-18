### Status
This document captures description of Obligations feature, which is in development. Feedback is welcome. 
* For current implementation state, see [features/obligation](https://github.com/eclipse/keti/tree/feature/obligations). 

### Definition
Obligation augments the interface contract between the policy engine (PDP) and enforcement point (PEP).  In addition to the actual access decision of either “Permit” or “Deny”, the policy engine may return some supplementary information to the enforcement point in the form of an Obligation. Obligations are a set of operations that must be performed by the PEP in conjunction with an authorization decision, e.g., “Permit, and in addition fulfill the indicated Obligation(s)” or, alternatively: “Deny, and in addition fulfill the indicated Obligation(s)”.  If the PEP does not understand, or cannot fulfill, any of the obligations, then it MUST act as if the PDP had returned a “Deny” authorization decision value.

Policy Decision Point (PDP) - Point which evaluates access requests against authorization policies before issuing access decisions.  In our case, PDP is represented by Keti.

Policy Enforcement Point (PEP) - Point which intercepts user's access request to a resource, makes a decision request to the PDP to obtain the access decision (i.e. access to the resource is approved or rejected), and acts on the received decision. In our case, PEP is represented by a Predix application utilizing ACS.

### Uses of Obligations
Obligations can be used to enforce the following:
* Control which fields (as well as what part of the field) of the resource are accessible to the requestor (This maps to the fields  specified in the select query in SQL).
* Control under what conditions is the resource accessible to the requestor (This maps to where clause in SQL).
* Specify action to be taken before resource is accessed, e.g., impersonate before accessing the resource
* Specify action to be taken after resource is accessed. e.g., send an email to the resource admin or  add to audit log 
* Resource entitlements ("which engines can user x access") - Policy authorizes a range of resources e.g. /engines .  After a decision is received the resource server applies further restrictions on which resource can be access by the user, based on conditions, which can only be efficiently applied by the resource server.  Such conditions, however can be stored in the obligations for the policy. One example of these conditions could be the 'root' nodes a user has access to in a hierarchical asset model. 

Example of Obligations:
* Notify the owner of a resource (perhaps via email) whenever that resource has been accessed by another user
* Audit authorized access on Permit or audit unauthorized access on Deny
* Show only last 4 digits of SSN from the representation of a resource before returning the requested resource to a member of a particular group

### Example of policy containing obligation expression
```json
{
  "name": "employee-records-access",
  "policies": [
    {
      "name": "Operator can read an emplyee record if he is assigned to the same site.",
      "target": {
        "name": "When operator reads a record",
        "resource": {
          "name": "record",
          "uriTemplate": "/employee-records/{site_id}/{record_id}"
        },
        "action": "GET",
        "subject": {
          "name": "Operator",
          "attributes": [
            {
              "issuer": "https://acs.attributes.int",
              "name": "site"
            }
          ]
        }
      },
      "conditions": [
        {
          "name": "",
          "condition": "match.single(subject.attributes('https://acs.attributes.int', 'site'), resource.uriVariable('site_id'))"
        }
      ],
      "effect": "PERMIT",
      "obligations": [
        "get-employee-record"
      ]
    },
    {
      "name": "Default",
      "effect": "DENY"
    }
  ],
  "obligationExpressions": [
    {
      "obligationId": "get-employee-record",
      "type": "CUSTOM",
      "actionTemplate": {
        "filter": "where site = '$resource_site' AND id = '$record_id'",
        "select": [
          {
            "name": "firstName"
          },
          {
            "name": "lastName"
          },
          {
            "name": "address",
            "lenStart": "0",
            "len": "11"
          },
          {
            "name": "ssn",
            "lenStart": "5",
            "len": "4"
          },
          {
            "name": "salary",
            "encrypt": "sha-256"
          }
        ]
      },
      "actionArguments": [
        {
          "name": "resource_site",
          "value": "resource.uriVariable('site_id')"
        },
        {
          "name": "record_id",
          "value": "resource.uriVariable('record_id')"
        }
      ]
    }
  ]
}
```
### Example of policy evaluation response containing resolved obligation
```json
{
  "timestamp": 0,
  "subjectAttributes": [
    {
      "issuer": "https://acs.attributes.int",
      "name": "site",
      "value": "sanramon"
    }
  ],
  "resolvedResourceUris": [
    "/employee-records/sanramon/123456"
  ],
  "effect": "PERMIT",
  "obligations": [
    {
      "obligationId": "get-employee-record",
      "type": "CUSTOM",
      "action": {
        "filter": "where site = 'sanramon' AND id='123456'",
        "select": [
          {
            "name": "firstName"
          },
          {
            "name": "lastName"
          },
          {
            "name": "address",
            "lenStart": "0",
            "len": "11"
          },
          {
            "name": "ssn",
            "lenStart": "5",
            "len": "4"
          },
          {
            "name": "salary",
            "encrypt": "sha-256"
          }
        ]
      }
    }
  ]
}
```