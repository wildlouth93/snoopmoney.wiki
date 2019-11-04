User

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| password digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|


Company

| column name   	| data type 	| details                   	|
|---------------	|-----------	|---------------------------	|
| id            	| integer   	| not null, primary key     	|
| company_name  	| string    	| not null                  	|
| symbol        	| string    	| not null, indexed, unique 	|
| price         	| integer   	| not null                  	|
| about         	| string    	| not null                  	|
| CEO           	| string    	|                           	|
| Employees     	| integer   	| not null                  	|
| Headquarters  	| string    	| not null                  	|
| Founded       	| integer   	| not null                  	|
| portfolio_id      	| integer   	| not null, indexed         	|
| collection_id 	| ??        	| ??                        	|
| watchlist_id  	| ??        	| ??                        	|


WatchList

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| companies_list 	| ??        	| ??                    	|
| user_id        	| integer   	| not null, foreign key 	|


Collection

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| name           	| string    	| not null              	|
| companies_list 	| ??        	| ??                    	|


News Item

| column_name 	| data_type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| title       	| string    	| not null              	|
| author      	| string    	| not null              	|
| body        	| string    	| not null              	|
| company_id  	| integer   	| not null              	|






