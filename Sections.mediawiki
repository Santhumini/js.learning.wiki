 encounters = encounters means An appointment is a patient visit/office visit.it will comes under encounters
code=(CPT/SNOMED-CT)

 "encounters": [
    {
      "_id": "62e7e116b3c02532ac87630a",
      "codes": {
        "SNOMED-CT": [
          "185470005"
        ]
      },
      "mood_code": "EVN",
      "_type": "Encounter",
      "start_time": 1655527607,
      "end_time": 1655527607,
      "authorDateTime": null,
      "description": "Office Visit",
      "admitType": null,
      "dischargeTime": 1646330400,
      "dischargeDisposition": null,
      "admitTime": 1646326800,
      "oid": "2.16.840.1.113883.3.464.1003.101.12.1016",
      "cda_identifier": {
        "_id": "62e7e116b3c02532ac87630b",
        "root": "1.3.6.1.4.1.115",
        "extension": "62e3ccadd17af703587cfd40"
      }
    },
    {
      "_id": "62e7e116b3c02532ac87630c",
      "codes": {
        "SNOMED-CT": [
          "185470005"
        ]
      },
      "mood_code": "EVN",
      "_type": "Encounter",
      "start_time": 1652849207,
      "end_time": 1652849207,
      "authorDateTime": null,
      "description": "Office Visit",
      "admitType": null,
      "dischargeTime": 1671732000,
      "dischargeDisposition": null,
      "admitTime": 1671728400,
      "oid": "2.16.840.1.113883.3.464.1003.101.12.1016",
      "cda_identifier": {
        "_id": "62e7e116b3c02532ac87630d",
        "root": "1.3.6.1.4.1.115",
        "extension": "62e3ccadd17af703587cfd41"
      }
    }
  ],
_________________________________________________________________________________________________________________________________________________________
assessments = find whether the patient suffers from depression or not and the patient who uses tobacco or not will fall under the assessment section. 
 code=(LOINC)

"assessments" :[
        {
            "_id" : "61d9e60b409e708bde4281a8",
            "codes" : {
                "LOINC" : [
                    "39240-7"
                ]
            },
            "mood_code" : "EVN",
            "_type" : "Procedure",
            "start_time" : 1650692175,
            "end_time" : 1491782400,
            "description" : "Tobacco Screening/Smoking Status",
            "anatomical_target" : null,
            "oid" : "2.16.840.1.113883.3.526.3.1278",
            "status_code" : {
                "HL7 ActStatus" : [
                    "performed"
                ]
            },
            "cda_identifier" : {
                "root" : "1.3.6.1.4.1.115",
                "extension" : "5b364c6bdfd0940ea1d9a8ef"
            },
            "values" : [
                {
                    "_id" : "61d9e60b409e708bde4281a9",
                    "_type" : "CodedResultValue",
                    "codes" : {
                        "SNOMED-CT" : [
                            "160619003"
                        ]
                    }
                }
            ]
        } 
		
	],
_________________________________________________________________________________________________________________________________________________________
immunizations = immunizations means Pneumococcal Vaccines injections it will comes under immunizations
code =(CVX,CPT)

"immunizations" : [
        {
            "_id" : "61d9e60b409e708bde427871",
            "codes" : {
                "CVX" : [
                    "141"
                ]
            },
            "mood_code" : "EVN",
            "_type" : "Immunization",
            "start_time" : 1644796800,
            "end_time" : 1644796800,
            "description" : "INFLUENZA VACCINE",
            "negationInd" : false,
            "oid" : "2.16.840.1.113883.3.526.3.1007",
            "status_code" : {
                "HL7 ActStatus" : [
                    "administered"
                ]
            },
            "negationInd" : true,
            "negationReason" :
            {
           "code" : "183964008",
            "code_system" : "SNOMED-CT",
            "codeSystem" : "SNOMED-CT"
            }
        }
    ],
_________________________________________________________________________________________________________________________________________________________
medications = medications means tablets syrups 
code =(RxNorm 197634)

 "medications": [
    {
      "_id": "62e7e11cb3c02532ac876413",
      "codes": {
        "SNOMED-CT": [
          "185795007"
        ]
      },
      "mood_code": "EVN",
      "_type": "Medication",
      "start_time": 1656860400,
      "end_time": 1656860400,
      "authorDateTime": 1656860400,
      "description": "Benzodiazepine",
      "status_code": {
        "HL7 ActStatus": [
          "ordered"
        ]
      },
      "administrationTiming": {
        "period": {
          "unit": "h",
          "value": 24
        }
      },
      "route": null,
      "dose": {
        "unit": null,
        "value": 0
      },
      "anatomical_approach": null,
      "productForm": null,
      "deliveryMethod": null,
      "typeOfMedication": null,
      "indication": null,
      "vehicle": null,
      "freeTextSig": "Benzodiazepine",
      "cumulativeMedicationDuration": {
        "scalar": 1,
        "units": "days"
      },
      "oid": "2.16.840.1.113883.3.526.3.1190",
      "cda_identifier": {
        "_id": "62e7e11cb3c02532ac876414",
        "root": "1.3.6.1.4.1.115",
        "extension": "62e3cca0d17af703587cfade"
      }
    }
   
  ],
_________________________________________________________________________________________________________________________________________________________
 procedures & intervention both are same = procedures means Treatment/Surgery/Colonoscopy/Physical activity counselling.it will comes under procedures
 code (CPT)

"procedures" : [
        {
            "_id" : "5e746baa19b34ae080339b0b",
            "codes" : {
                "CPT" : [
                    "99407"
                ]
            },
            "mood_code" : "EVN",
            "_type" : "Procedure",
            "start_time" : 1647504000,
            "end_time" : 1647504000,
            "description" : "",
            "anatomical_target" : null,
            "oid" : "2.16.840.1.113883.3.526.3.509",
            "status_code" : {
                "HL7 ActStatus" : [
                    "ordered",
                    "performed"
                ]
            },
            "cda_identifier" : {
                "_id" :"5e746baa19b34ae080339b0c",
                "root" : "1.3.6.1.4.1.115",
                "extension" : "59ca3a3a63623904b4b9337a"
            }
        }
    ],  	
_________________________________________________________________________________________________________________________________________________________
 vital_signs = vital_signs means Height , weight , BMI , BP systolic , BP diastolic , Pulse. it will comes under vital_signs
 code (LONIC codes)

"vital_signs": [
    {
      "_id": "62930ff8bdca224fdad71b86",
      "codes": {
        "LOINC": [
          "8462-4"
        ]
      },
      "mood_code": "EVN",
      "_type": "LabResult",
      "time": 1642464000,
      "description": "BMI ratio",
      "referenceRange": null,
      "negationInd": false,
      "oid": "",
      "status_code": {
        "HL7 ActStatus": [
          "performed"
        ]
      },
      " cda_identifier": {
        "_id": "62930ff8bdca224fdad71b27",
        "root": "8e31a3ed-4649-4454-a306-b9917e013b0e",
        "extension": null
      },
      "negationInd" : true,
            "negationReason" :
            {
           "code" : "79899007",
            "code_system" : "SNOMED-CT",
            "codeSystem" : "SNOMED-CT"
        }
    }
  ],

_________________________________________________________________________________________________________________________________________________________

  "dischargeDisposition" : {
"code" : "428371000124100",
"codeSystemOid" : "2.16.840.1.113883.6.96",
  "codeSystem" : "SNOMED-CT"
}

_________________________________________________________________________________________________________________________________________________________

"negationInd" : true,
"negationReason" :
{
"code" : "183964008",
"code_system" : "SNOMED-CT",
"codeSystem" : "SNOMED-CT"
   }

_________________________________________________________________________________________________________________________________________________________
