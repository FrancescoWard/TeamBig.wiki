**Account**

**Contact**
**2 Record Types: Doctor and Customer**
Doctor:
Languages - multi select pick list denoting what languages the doctor speaks
Specialty - pick list denoting what specialty the doctor has
Gender - pick list denoting the gender of the doctor
Residence - lookup relationship to Residence

Customer:

**Appointment**
Start_Time - Start time of the Appointment
End_Time - End time of the Appointment, formula field one hour after Start_Time
Status - pick list denoting whether or not the doctor accepts the Appointment
Message - Doctor's reason for cancelling an Appointment

**ContactAppointment**
Contact - master-detail relationship with Contact
Appointment - master-detail relationship with Appointment

**Residence**
Street_Address - text
City - text
State - text
Country - text
Postal_Code - number