# Ready Response Redux Store Shape
````
store = { 
     session: { 
            user: {
                user information
            }
     },
     addresses: {
              allAddresses: [
                         list of all addresses
              ],
              singleAddress: {
                         single address information
              }
     },
     inspections: {
               allInspections: [
                            list of all inspections
               ],
               singleInspection: {
                            single inspection information
               }
     },
     inspectionTypes: {
                   allInspectionTypes: [
                                   list of all inspections types
                   ],
                   singleInspectionType: {
                                   single inspection type information
                   } 
     }
}
````