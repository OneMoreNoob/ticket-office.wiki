# Concrete Use Cases

## Reservations
| User Action                               | System Response                                                                                          |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------|
| The employee enters day and movie         | The system displays the sessions available                                                              |
| The employee selects a session            | The system checks if there are seats. Displays "No Seats Left"  or  displays reservation details window. |
| The employee enters name, phone and seats | Displays confirmation message. Employee confirms. The system creates and stores reservation                               | 
## Ticket Sales
| User Action                       | System Response                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------|
| The employee enters day and movie | The system displays the sessions availables                                                           |
| The employee selects a session    | The system checks if there are seats. Displays "No Seats Left" or displays interface to choose seats. |
| The employee chooses seats        | Displays confirmation message.                                                                        |
| The employee confirms             | The system creates and stores sale; Displays "ticket".                                                |
| The employee prints ticket        | The system prints                                                                                     |
## Ticket Sale from reservation
| User Action                             | System Response                                                                                                              |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| The employee enters name and phone number | The system retrieves date, movie and the hour of projection.  Displays interface to choose seats. |
| The employee chooses seats                | Displays confirmation message.                                                                                               |
| Employee confirms                         | The reservation is deleted. The system creates and stores sale; Displays "ticket".                                                                       |
| The employee prints ticket                | The system prints                                                                                                            |