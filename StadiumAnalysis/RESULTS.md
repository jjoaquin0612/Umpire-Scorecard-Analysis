# Stadium Mining Results
#### Notes
- `stadium_analysis.ipynb` needs `dataFull.csv` to run
- The original dataset didn't include a `Stadium_Played` column, so we added it by mapping the `Home` team column to its corresponding MLB stadium  
- `stadium_analysis.ipynb` created `umpire_data.csv` which was used for `UmpireAnalysis`  
- `stadium_report.csv` holds all of the best/worst umpires at each stadium along with the umpire that has been behind home plate the most
- `stadium_averages` holds the averages of a select few metrics for umpires across all MLB stadiums  

Every MLB team has its own stadium, but some have either changed names or relocated. To fix this, we'll label them by their current name (2026), regardless of what they were called previously. However, if a team/stadium relocated, a cutoff date handles the switch, and both will have separate data. Thankfully, only two relocations have happened from 2018 to 2026: the Texas Rangers and the Athletics.   

Below you will find all 30 MLB teams, their stadium names and how many games have been played there, the top 5 top/bottom umpires ranked by `AAE_z` (accuracy above expected, z-score), the umpire who has umpired the most games behind home plate, and the averages of `Accuracy Above Expected` (AAE), `Consistency`, `Favor (Home)`, and `Num. Challenged` (challenges per game).  

## Arizona Diamondbacks
**Stadium:** Chase Field  
**Games:** 682  
**AAE:** 0.19%  
**Consistency:** 93.43%  
**Favor:** 0.049    
**Num. Challenged:** 3.96  
**Most Games:** Doug Eddings (16)

### Top 5 Umpires 
(with a minimum of 5 games umpired at the stadium)
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Jeremy Riggs | 5 | 1.03 |
| Pat Hoberg | 5 | 0.88 |
| Will Little | 7 | 0.87 |
| Alex Tosi | 9 | 0.82 |
| Jeremie Rehak | 8 | 0.73 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Andy Fletcher | 6 | -1.47 |
| Ted Barnett | 12 | -1.05 |
| CB Bucknor | 9 | -1.01 |
| Larry Vanover | 5 | -0.87 |
| Rob Drake | 14 | -0.69 |

## Athletics
**Original Stadium:** Oakland Coliseum (1968-2024)  
**Games:** 516      
**AAE:** 0.25%    
**Consistency:** 93.3%  
**Favor:** -0.039  
**Num. Challenged:** Challenges did not exist yet    
**Most Games:** Brian Knight (14)  

### Top 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| John Libka | 8 | 1.46 |
| Lance Barksdale | 6 | 1.06 |
| Edwin Moscoso | 5 | 0.61 |
| Will Little | 8 | 0.59 |
| Todd Tichenor | 7 | 0.54 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Hunter Wendelstedt | 6 | -1.21 |
| Brian O'Nora | 6 | -0.99 |
| Ted Barnett | 8 | -0.87 |
| Laz Diaz | 6 | -0.75 |
| Mike Muchlinksi | 8 | -0.71 |

**Current Stadium:** Sutter Health Park (2025-present)  
**Games:** 161      
**AAE:** -0.15%    
**Consistency:** 94.12%  
**Favor:** 0.019  
**Num. Challenged:** 4.88  
**Most Games:** Brian Walsh (4)  
**Top and Bottom 5 Umpires:** No umpires have more than 5 games behind home plate  

## Atlanta Braves
**Stadium:** Truist Park  
**Games:** 702  
**AAE:** 0.52%  
**Consistency:** 93.77%  
**Favor:** 0.088  
**Num. Challenged:** 4.03  
**Most Games:** Carlos Torres (16)  

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Ryan Blakney | 5 | 1.14 |
| Quinn Wolcott | 8 | 1.14 |
| Jeremie Rehak | 6 | 1.03 |
| Jansen Visconti | 8 | 0.96 |
| Gabe Morales | 8 | 0.96 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| CB Bucknor | 8 | -0.90 |
| Andy Fletcher | 10 | -0.89 |
| Joe West | 5 | -0.81 |
| Tom Hallion | 6 | -0.76 |
| Scott Barry | 5 | -0.74 |

## Baltimore Orioles
**Stadium:** Oriole Park   
**Games:** 678      
**AAE:** 0.53%    
**Consistency:** 93.79%    
**Favor:** -0.014    
**Num. Challenged:** 4.04   
**Most Games:** Ryan Additon (14)  

### Top 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Junior Valentine | 5 | 1.31 |
| Alex MacKay | 5 | 1.01 |
| Phil Cuzzi | 9 | 0.98 |
| John Tumpane | 9 | 0.95 |
| Todd Tichenor | 9 | 0.85 |

### Bottom 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Lance Barrett | 10 | -0.89 |
| Rob Drake | 5 | -0.88 |
| Doug Eddings | 7 | -0.65 |
| Ed Hickox | 5 | -0.65 |
| Alfonso Marquez | 5 | -0.61 |

## Boston Red Sox
**Stadium:** Fenway Park  
**Games:** 682  
**AAE:** 0.59%  
**Consistency:** 93.59%  
**Favor:** 0.025  
**Num. Challenged:** 3.88  
**Most Games:** Laz Diaz (13)    

### Top 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Adam Beck | 6 | 1.25 |
| Paul Clemons | 6 | 1.20 |
| Jansen Visconti | 8 | 1.18 |
| John Tumpane | 9 | 0.97 |
| Mark Ripperger | 11 | 0.91 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Laz Diaz | 13 | -0.71 |
| Manny Gonzales | 7 | -0.70 |
| Adrian Johnson | 5 | -0.66 |
| Dan Iassogna | 12 | -0.49 |
| Jim Wolf | 7 | -0.49 |

## Chicago Cubs
**Stadium:** Wrigley Field  
**Games:** 680  
**AAE:** 0.1%  
**Consistency:** 93.45%  
**Favor:** 0.038  
**Num. Challenged:** 4.53  
**Most Games:** Bruce Dreckman (15)

### Top 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Todd Tichenor | 6 | 0.89 |
| Alan Porter | 7 | 0.84 |
| Eric Cooper | 5 | 0.75 |
| Will Little | 9 | 0.75 |
| Edwin Moscoso | 7 | 0.62 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Brian O'Nora | 5 | -1.02 |
| Ramon De Jesus | 5 | -0.91 |
| Malachi Moore | 6 | -0.83 | 
| Alfonso Marquez | 5 | -0.81 | 
| Roberto Ortiz | 9 | -0.85 |

## Chicago White Sox
**Stadium:** Rate Field  
**Games:** 676  
**AAE:** 0.16%  
**Consistency:** 93.8%  
**Favor:** 0.0 (even)  
**Num. Challenges:** 4.90  
**Most Games:** Dan Bellino (19)  

### Top 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Alan Porter | 9 | 0.74 |
| Jordan Baker | 9 | 0.70 |
| Adam Hamari | 8 | 0.66 |
| Ben May | 11 | 0.56 |
| Edwin Moscoso | 9 | 0.50 |

### Bottom 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Brian O'Nora | 5 | -1.23 |
| Ron Kulpa | 6 | -0.84 |
| John Tumpane | 5 | -0.80 | 
| Mark Wegner | 6 | -0.71 |
| Roberto Ortiz | 6 | -0.67 |

## Cincinnati Reds
**Stadium:** Great American Ballpark  
**Games:** 668  
**AAE:** 0.02%  
**Consistency:** 93.55%  
**Favor:** -0.041  
**Num. Challenged:** 4.37  
**Most Games:** Brian O'Nora (12)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Chris Segal | 5 | 0.93 |
| Jeremie Rehak | 7 | 0.93 |
| Nate Tomlinson | 6 | 0.59 |
| Edwin Moscoso | 6 | 0.54 |
| Jansen Visconti | 5 | 0.52 |

### Bottom 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| CB Bucknor | 7 | -1.37 |
| Larry Vanover | 8 | -1.13 |
| Bruce Dreckman | 10 | -1.09 |
| Carlos Torres | 9 | -0.93 |
| Ed Hickox | 6 | -0.90 |

## Cleveland Guardians
**Stadium:** Progressive Field  
**Games:** 694  
**AAE:** 0.33%  
**Consistency:** 93.69%  
**Favor:** 0.039  
**Num. Challenged:** 4.56  
**Most Games:** Chad Fairchild (15)  

### Top 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Ben May | 7 | 1.04 |
| Tripp Gibson | 8 | 1.01 |
| Jeremie Rehak | 9 | 0.87 |
| Adam Beck | 11 | 0.85 |
| Bill Miller | 8 | 0.78 |

### Bottom 5 Umpires 
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| John Tumpane | 6 | -0.93 |
| Tom Hanahan | 8 | -0.93 |
| Rob Drake | 8 | -0.87 |
| Laz Diaz | 7 | -0.84 |
| Brian O'Nora | 8 | -0.83 |

## Colorado Rockies
**Stadium:** Coors Field  
**Games:** 677  
**AEE:** 0.3%  
**Consistency:** 93.44%  
**Favor:** 0.038  
**Num. Challenged:** 4.58  
**Most Games:** Adam Hamari (23)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Will Little | 6 | 0.88 |
| Lance Barksdale | 9 | 0.78 |
| Alex MacKay | 7 | 0.74 |
| Pat Hoberg | 7 | 0.73 | 
| Nic Lentz | 17 | 0.73 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Mike Estabrook | 5 | -1.43 |
| Ed Hickox | 5 | -1.13 |
| Hunter Wendelstedt | 7 | -1.02 |
| Andy Fletcher | 8 | -0.90 |
| D.J. Reyburn | 7 | -0.86 |

## Detroit Tigers
**Stadium:** Comerica Park  
**Games:** 673  
**AEE:** 0.53%  
**Consistency:** 93.8%  
**Favor:** 0.001  
**Num. Challenged:** 4.22  
**Most Games:** Adam Beck (12)  

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Nestor Ceja | 7 | 0.97 |
| Brennan Miller | 5 | 0.88 |
| Will Little | 10 | 0.82 |
| Quinn Wolcott | 6 | 0.80 |
| Erich Bacchus | 8 | 0.76 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Laz Diaz | 8 | -0.87 |
| Cory Blaser | 6 | -0.73 |
| Andy Fletcher | 10 | -0.47 |
| Scott Barry | 8 | -0.46 |
| CB Bucknor | 9 | -0.44 |

## Houston Astros
**Stadium:** Daikan Park  
**Games:** 719  
**AEE:** 0.24%  
**Consistency:** 93.58%  
**Favor:** 0.009  
**Num. Challenged:** 4.71  
**Most Games:** Stu Scheurwater (15)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| John Libka | 8 | 1.02 |
| Pat Hoberg | 11 | 0.95 |
| Tony Randazzo | 6 | 0.89 |
| Lance Barksdale | 8 | 0.89 |
| Mark Ripperger | 14 | 0.76 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| CB Bucknor | 6 | -1.59 |
| Malachi Moore | 6 | -0.99 |
| Mark Carlson | 8 | -0.88 |
| Jerry Meals | 7 | -0.83 |
| Dan Iassogna | 8 | -0.81 |

## Kansas City Royals
**Stadium:** Kauffman Stadium  
**Games:** 675  
**AEE:** 0.36%  
**Consistency:** 93.83%  
**Favor:** -0.033  
**Num. Challenged:** 4.38  
**Most Games:** Sean Barber (13)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Nate Tomlinson | 5 | 1.00 |
| Alan Porter | 6 | 0.99 |
| Jansen Visconti | 7 | 0.97 |
| Shane Livensparger | 8 | 0.93 |
| Mark Wegner | 6 | 0.88 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Ed Hickox | 5 | -1.41 |
| Malachi Moore | 7 | -0.80 |
| Bruce Dreckman | 11 | -0.78 |
| Larry Vanover | 5 | -0.77 |
| Mike Muchlinksi | 6 | -0.72 |

## Los Angeles Angels
**Stadium:** Angel Stadium  
**Games:** 673  
**AEE:** 0.28%  
**Consistency:** 93.46%  
**Favor:** 0.013  
**Num. Challenged:** 4.03  
**Most Games:** Cory Blaser (13)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Alan Porter | 8 | 1.04 |
| Ramon De Jesus | 7 | 0.82 |
| Jansen Visconti | 10 | 0.79 |
| Pat Hoberg | 7 | 0.78 |
| Mark Wegner | 6 | 0.76 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Laz Diaz | 7 | -1.07 |
| Hunter Wendelstedt | 6 | -1.04 |
| CB Bucknor | 8 | -0.91 |
| Chad Fairchild | 5 | -0.70 |
| Jerry Meals | 5 | -0.54 |

## Los Angeles Dodgers
**Stadium:** Dodger Stadium  
**Games:** 725  
**AEE:** 0.26%  
**Consistency:** 93.34%   
**Favor:** 0.029  
**Num. Challenged:** 4.36  
**Most Games:** Dan Bellino (16)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Nestor Ceja | 6 | 1.14 |
| Pat Hoberg | 7 | 1.02 |
| Edwin Moscoso | 10 | 0.74 |
| Erich Bacchus | 6 | 0.68 |
| Alan Porter | 10 | 0.66 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Carlos Torres | 5 | -1.30 |
| CB Bucknor | 8 | -0.88 |
| Ted Barnett | 8 | -0.79 |
| Dan Iassogna | 8 | -0.73 |
| Laz Diaz | 7 | -0.67 |

## Miami Marlins 
**Stadium:** LoanDepot Park  
**Games:** 675  
**AEE:** 0.33%  
**Consistency:** 93.6%  
**Favor:** -0.042  
**Num. Challenged:** 4.43  
**Most Games:** Jansen Visconti

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Alan Porter | 5 | 1.65 |
| Nate Tomlinson | 7 | 0.87 |
| Carlos Torres | 10 | 0.64 |
| Mark Ripperger | 6 | 0.62 |
| Jeremie Rehak | 6 | 0.61 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Joe West | 6 | -1.03 |
| Angel Hernandez | 10 | -0.77 |
| Doug Eddings | 8 | -0.68 |
| CB Bucknor | 7 | -0.66 |
| Mark Carlson | 8 | -0.53 |

## Milwaukee Brewers
**Stadium:** American Family Field  
**Games:** 697  
**AEE:** 0.17%  
**Consistency:** 93.39%  
**Favor:** 0.045  
**Num. Challenged:** 4.42  
**Most Games:** Chris Segal (14)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Nic Lentz | 7 | 0.94 |
| Nate Tomlinson | 5 | 0.82 |
| Jansen Visconti | 6 | 0.76 |
| Alan Porter | 9 | 0.76 |
| Derek Thomas | 6 | 0.67 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Malachi Moore | 6 | -0.90 |
| Brian O'Nora | 6 | -0.89 |
| Vic Carapazza | 8 | -0.84 |
| Sam Holbrook | 5 | -0.84 |
| Tom Hanahan | 6 | -0.83 |

## Minnesota Twins
**Stadium:** Target Field  
**Games:** 678  
**AEE:** 0.34%  
**Consistency:** 93.59%  
**Favor:** 0.027  
**Num. Challenged:** 5.12  
**Most Games:** Jeremie Rehak (15)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Alan Porter | 5 | 1.40 |
| Will Little | 8 | 1.28 |
| Chris Guccione | 5 | 0.97 |
| Nestor Ceja | 9 | 0.66 |
| Mark Wegner | 5 | 0.65 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Joe West | 5 | -1.00 |
| Laz Diaz | 12 | -0.98 |
| Ron Kulpa | 7 | -0.64 |
| Mike Estabrook | 9 | -0.60 |
| Andy Fletcher | 5 | -0.53 |

## New York Mets
**Stadium:** Citi Field  
**Games:** 681  
**AEE:** -0.02%  
**Consistency:** 93.51%   
**Favor:** 0.105  
**Num. Challenged:** 4.41  
**Most Games:** Nic Lentz (14)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Jansen Visconti | 8 | 0.63 |
| John Libka | 6 | 0.57 |
| Ben May | 11 | 0.52 |
| Vic Carapazza | 9 | 0.48 |
| Adam Hamari | 12 | 0.39 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Rob Drake | 5 | -1.28 |
| Marvin Hudson | 9 | -0.98 |
| Brian O'Nora | 10 | -0.92 |
| Charlie Ramos | 6 | -0.88 |
| Larry Vanover | 6 | -0.87 |

## New York Yankees
**Stadium:** Yankee Stadium  
**Games:** 703  
**AEE:** 0.21%  
**Consistency:** 93.5%  
**Favor:** 0.118  
**Num. Challenged:** 4.86  
**Most Games:** Carlos Torres (15)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Tripp Gibson | 7 | 1.27 |
| Jansen Visconti | 10 | 1.02 |
| Jeff Nelson | 7 | 0.82 |
| John Libka | 9 | 0.75 |
| Will Little | 9 | 0.74 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Laz Diaz | 12 | -1.13 |
| Brennan Miller | 6 | -1.08 |
| CB Bucknor | 6 | -0.91 |
| Bruce Dreckman | 6 | -0.89 |
| Alfonso Marquez | 6 | -0.86 |

## Philadelphia Phillies
**Stadium:** Citizens Bank Park  
**Games:** 695  
**AEE:** 0.43%  
**Consistency:** 93.67%  
**Favor:** 0.016  
**Num. Challenged:** 4.41  
**Most Games:** Sean Barber (17)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Quinn Wolcott | 10 | 1.17 |
| Alex Tosi | 8 | 1.03 |
| John Libka | 7 | 0.91 |
| Pat Hoberg | 5 | 0.78 |
| Ryan Blakney | 12 | 0.75 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Brock Ballou | 7 | -1.15 |
| Ron Kulpa | 5 | -1.03 |
| Laz Diaz | 10 | -0.94 |
| Kerwin Danley | 5 | -0.86 |
| Rob Drake | 5 | -0.86 |

## Pittsburgh Pirates
**Stadium:** PNC Park  
**Games:** 675  
**AEE:** 0.16%  
**Consistency:** 93.46%  
**Favor:** 0.038  
**Num. Challenged:** 4.26  
**Most Games:** Jansen Visconti (18) 

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Will Little | 6 | 1.25 |
| Pat Hoberg | 5 | 1.06 |
| Nate Tomlinson | 7 | 1.04 |
| Nic Lentz | 10 | 0.77 |
| Alex Tosi | 5 | 0.64 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Ted Barnett | 6 | -1.82 |
| Mike Winters | 5 | -0.84 |
| Larry Vanover | 5 | -0.80 |
| Stu Scheurwater | 5 | -0.75 |
| Chad Whitson | 6 | -0.69 |

## San Diego Padres
**Stadium:** Petco Park  
**Games:** 685  
**AEE:** 0.13%  
**Consistency:** 93.32%  
**Favor:** 0.015  
**Num. Challenged:** 4.58  
**Most Games:** Mark Ripperger (21)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Will Little | 5 | 1.12 |
| Nick Mahrley | 7 | 1.01 |
| Emil Jimenez | 5 | 0.72 |
| Alex Tosi | 8 | 0.64 |
| Edwin Moscoso | 11 | 0.59 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Hunter Wendelstedt | 7 | -1.79 |
| Laz Diaz | 7 | -1.31 |
| Rob Drake | 11 | -0.98 |
| Larry Vanover | 6 | -0.77 |
| Ted Barnett | 7 | -0.71 |

## San Francisco Giants
**Stadium:** Oracle Park  
**Games:** 677  
**AEE:** 0.02%  
**Consistency:** 93.31%  
**Favor:** 0.016  
**Num. Challenged:** 4.53  
**Most Games:** Quinn Wolcott (14)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| John Libka | 7 | 0.91 |
| Jeremie Rehak | 7 | 0.82 |
| Junior Valentine | 8 | 0.80 |
| Adam Hamari | 10 | 0.77 |
| Alex Tosi | 5 | 0.74 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Emil Jimenez | 5 | -1.44 |
| Rob Drake | 11 | -1.23 |
| Doug Eddings | 13 | -1.09 |
| Andy Fletcher | 10 | -0.92 |
| Adrian Johnson | 11 | -0.84 |

## Seattle Mariners
**Stadium:** T-Mobile Park  
**Games:** 677  
**AEE:** 0.04%  
**Consistency:** 93.52%  
**Favor:** 0.087  
**Num. Challenged:** 4.16  
**Most Games:** Tripp Gibson (18)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Jansen Visconti | 7 | 0.63 |
| Tripp Gibson | 18 | 0.57 |
| Edwin Moscoso | 7 | 0.56 |
| Ryan Wills | 5 | 0.52 |
| Will Little | 8 | 0.47 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| James Hoye | 5 | -1.26 |
| Mark Carlson | 6 | -1.04 |
| Larry Vanover | 6 | -0.83 |
| Laz Diaz | 6 | -0.83 |
| Rob Drake | 12 | -0.78 |

## St. Louis Cardinals
**Stadium:** Bsuch Stadium  
**Games:** 679  
**AEE:** 0.47%  
**Consistency:** 93.43%  
**Favor:** 0.001  
**Num. Challenged:** 3.80  
**Most Games:** Jansen Visconti (13)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Mark Ripperger | 8 | 1.05 |
| Nic Lentz | 8 | 0.95 |
| Jeremie Rehak | 10 | 0.92 |
| Jansen Visconti | 13 | 0.85 |
| Will Little | 11 | 0.78 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Jerry Meals | 6 | -1.10 |
| Tom Hallion | 6 | -0.86 |
| Brian O'Nora | 5 | -0.85 |
| Ed Hickox | 5 | -0.81 |
| Dan Iassogna | 10 | -0.76 |

## Tampa Bay Rays
**Stadium:** Tropicana Field  
**Games:** 703  
**AEE:** 0.29%  
**Consistency:** 93.66%  
**Favor:** -0.050  
**Num. Challenged:** 4.18  
**Most Games:** Vic Carapazza (18)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Jeff Nelson | 7 | 0.96 |
| Brock Ballou | 7 | 0.83 |
| Quinn Wolcott | 7 | 0.77 |
| Ben May | 9 | 0.77 |
| Jim Wolf | 10 | 0.69 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Paul Nauert | 6 | -1.23 | 
| Joe West | 6 | -1.00 |
| Larry Vanover | 6 | -1.00 |
| Chris Segal | 5 | -0.95 |
| Bruce Dreckman | 14 | -0.91 |

## Texas Rangers
**Original Stadium:** Globe Life Park in Arlington (1994-2019)  
**Games:** 162  
**AEE:** -0.37%  
**Consistency:** 93.04%  
**Favor:** 0.014  
**Num. Challenged:** Challenges did not exist yet  
**Most Games:** Alan Porter, Bill Miller, Todd Tichenor (5)

### Umpires
(only 3 umpires have at least 5 games)
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Bill Miller | 5 | -0.11 |
| Alan Porter | 5 | -0.16 |
| Todd Tichenor | 5 | -0.52 |

**Current Stadium:** Globe Life Field (2020-present)  
**Games:** 519  
**AEE:** 0.08%  
**Consistency:** 93.57%  
**Favor:** 0.029  
**Num. Challenged:** 3.64  
**Most Games:** Bill Miller (12)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| John Libka | 7 | 0.81 |
| Edwin Moscoso | 5 | 0.71 |
| Jeff Nelson | 5 | 0.56 |
| Manny Gonzalez | 5 | 0.52 |
| Nestor Ceja | 9 | 0.47 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Rob Drake | 5 | -1.62 |
| John Bacon | 5 | -1.02 |
| Brian O'Nora | 7 | -0.97 |
| Adam Hamari | 7 | -0.91 |
| Scott Barry | 5 | -0.89 |

## Toronto Blue Jays
**Stadium:** Rogers Centre / Skydome  
**Games:** 684  
**AEE:** 0.17%  
**Consistency:** 93.45%  
**Favor:** 0.085  
**Num. Challenged:** 4.11  
**Most Games:** Erich Bacchus (13)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Alex Tosi | 7 | 1.11 |
| Nestor Ceja | 8 | 0.90 |
| Jeremie Rehak | 9 | 0.87 |
| John Libka | 8 | 0.81 |
| Nic Lentz | 8 | 0.76 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Lance Barrett | 12 | -1.09 |
| Ed Hickox | 5 | -1.07 |
| CB Bucknor | 5 | -1.07 |
| Andy Fletcher | 9 | -0.93 |
| Marvin Hudson | 5 | -0.92 |

## Washington Nationals
**Stadium:** Nationals Park  
**Games:** 682  
**AEE:** 0.21%  
**Consistency:** 93.5%  
**Favor:** -0.056  
**Num. Challenged:** 4.14  
**Most Games:** Chris Segal (14)

### Top 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Mike Estabrook | 6 | 0.83 |
| Mark Wegner | 7 | 0.76 |
| Will Little | 8 | 0.74 |
| Pat Hoberg | 5 | 0.67 |
| Alan Porter | 12 | 0.64 |

### Bottom 5 Umpires
| Umpire | Games | AAE_z |
| :--- | :--- | :--- |
| Andy Fletcher | 5 | -1.03 |
| Kerwin Danley | 6 | -0.96 |
| Larry Vanover | 13 | -0.76 |
| Bill Miller | 6 | -0.70 |
| Vic Carapazza | 8 | -0.62 |

## Which Teams Do Umpires Favor More?
Umpire favor measures how much an umpire's missed ball or strike calls tilted run expectancy toward one team over the other. The `Favor (Home)` column in `dataFull.csv` represents umpire favor, where a positive number means the umpire favored the home team and a negative number means the umpire favored the away team.  

<img width="450" height="550" alt="image" src="https://github.com/user-attachments/assets/87c6d325-4763-48d8-a5d5-c73076dadc9a" />

This chart shows each stadium's umpire favor from 2018 to 2026. Stadiums with a blue bar have a positive `Favor (Home)`, meaning umpires have tended to favor the home team. Stadiums with a red bar have a negative `Favor (Home)`, meaning umpires have tended to favor the away team. You can see there's a huge difference between the most and least favorable teams, which are the Yankees (Yankee Stadium) at the top and the Nationals (Nationals Park) at the bottom.

## Which Stadiums Have the Most Challenges?
Since any team can challenge a pitch in a game regardless of whether they're home or away, this bar chart focuses less on how much a certain team challenges and instead on how many challenges per game there are in each stadium. Technically, teams play more games at their home stadium than at any other stadium, so it is plausible that, for example, the Minnesota Twins, who play at Target Field, challenge umpires' calls more than any other team. 

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/20731c40-0096-4e27-ad32-b77362b5602e" />



## Which Stadiums Have the Most Anomalous Games?

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/b8c4a25c-6bc0-42b1-bf51-4d9f51c653fc" />

Like the umpire anomaly analysis in the `UmpireAnalysis` folder, this chart tracks how many of those anomaly games happened at certain stadiums. The two stadiums with the highest share of anomaly games are stadiums that were either relocated to or from. It's funny to note that Globe Life Park in Arlington, home of the Texas Rangers for 26 years until the end of the 2019 season, relocated due to complaints of brutal summer heat and no shade from the sun. This could result in poor umpire output and a fair share of anomaly games.

For the rest of the stadiums high on the anomaly list, there are lots of complaints about poor visibility from home plate as a result of a stadium's batter's eye. A batter's eye helps the batter (or an umpire) see the baseball come in from the pitcher's hand by constructing a large, dark, and non-reflective surface in the outside part of center field, in line with home plate and the mound. Below is an example of what a batter's eye from home plate would look like:

[sportsfield.com](https://www.sportsfield.com/products/baseball-softball-equipment/batters-eye/])  
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/d01ad24d-f99f-4369-85e9-82a4720efd31" />

If a stadium has a poorly designed batter's eye, it is extremely tough for a batter and an umpire to see a ball thrown by a pitcher since the ball is tiny, white, and can easily blend into an object in the background. It is no coincidence that the stadiums with the highest number of anomalous games have issues with visibility from home plate.
