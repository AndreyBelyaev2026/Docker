docker node update docker-swarm1 --label-rm database:true

docker node inspect docker-swarm1
[
    {
        "ID": "xkdmq65tm4gbgwvj7cx7mq9xq",
        "Version": {
            "Index": 229
        },
        "CreatedAt": "2026-05-25T11:26:07.233083734Z",
        "UpdatedAt": "2026-05-25T12:26:19.972221618Z",
        "Spec": {
            "Labels": {
                "database": "true"
            },
            "Role": "manager",
            "Availability": "active"
        },
        "Description": {
            "Hostname": "docker-swarm1",
            "Platform": {
                "Architecture": "x86_64",
                "OS": "linux"
            },
            "Resources": {
                "NanoCPUs": 1000000000,
                "MemoryBytes": 2069729280
            },
            "Engine": {
                "EngineVersion": "29.5.2",
                "Plugins": [
                    {
                        "Type": "Log",
                        "Name": "awslogs"
                    },
                    {
                        "Type": "Log",
                        "Name": "fluentd"
                    },
                    {
                        "Type": "Log",
                        "Name": "gcplogs"
                    },
                    {
                        "Type": "Log",
                        "Name": "gelf"
                    },
                    {
                        "Type": "Log",
                        "Name": "journald"
                    },
                    {
                        "Type": "Log",
                        "Name": "json-file"
                    },
                    {
                        "Type": "Log",
                        "Name": "local"
                    },
                    {
                        "Type": "Log",
                        "Name": "splunk"
                    },
                    {
                        "Type": "Log",
                        "Name": "syslog"
                    },
                    {
                        "Type": "Network",
                        "Name": "bridge"
                    },
                    {
                        "Type": "Network",
                        "Name": "host"
                    },
                    {
                        "Type": "Network",
                        "Name": "ipvlan"
                    },
                    {
                        "Type": "Network",
                        "Name": "macvlan"
                    },
                    {
                        "Type": "Network",
                        "Name": "null"
                    },
                    {
                        "Type": "Network",
                        "Name": "overlay"
                    },
                    {
                        "Type": "Volume",
                        "Name": "local"
                    }
                ]
            },
            "TLSInfo": {
                "TrustRoot": "-----BEGIN CERTIFICATE-----\nMIIBajCCARCgAwIBAgIUcNoCtJR+OTrfvoZaEdn3bi/oFNMwCgYIKoZIzj0EAwIw\nEzERMA8GA1UEAxMIc3dhcm0tY2EwHhcNMjYwNTI1MTEyMTAwWhcNNDYwNTIwMTEy\nMTAwWjATMREwDwYDVQQDEwhzd2FybS1jYTBZMBMGByqGSM49AgEGCCqGSM49AwEH\nA0IABHLHiFxMhq+PkkRtRTIzCQ/FigzSmcloeN/RmJNCe7fSb0OhGig6t4sta70+\nST/qfj7pRadP0Mz67CGqlmuRy0WjQjBAMA4GA1UdDwEB/wQEAwIBBjAPBgNVHRMB\nAf8EBTADAQH/MB0GA1UdDgQWBBSDWtecTNoOGx8r2kEuq7egQoQZgjAKBggqhkjO\nPQQDAgNIADBFAiEA48zEyGyG0P3ho505MSYW3OjOmndK7/XqBgLpar/BXmUCIGQ5\n9e8JKZsYjziav4pM2PVW4KfVngVCW2srwByMrFxC\n-----END CERTIFICATE-----\n",
                "CertIssuerSubject": "MBMxETAPBgNVBAMTCHN3YXJtLWNh",
                "CertIssuerPublicKey": "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEcseIXEyGr4+SRG1FMjMJD8WKDNKZyWh439GYk0J7t9JvQ6EaKDq3iy1rvT5JP+p+PulFp0/QzPrsIaqWa5HLRQ=="
            }
        },
        "Status": {
            "State": "ready",
            "Addr": "172.17.5.82"
        },
        "ManagerStatus": {
            "Leader": true,
            "Reachability": "reachable",
            "Addr": "172.17.5.82:2377"
        }
    }
]
