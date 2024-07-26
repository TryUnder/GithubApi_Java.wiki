# Endpoints

## Get User Repositories
    URL: http://localhost:8080/api/github/users/{user}/repositories <br />
    METHOD: GET <br />
    Description: Fetches the specified repositories of a given GitHub username. <br />
    Path parameters:
        - username GitHub username whose repositories are to be fetched.
    Response:
        - 200 OK - A list of repositories with branches.
        - 404 Not Found - If the user does not exist.
### Example request
    GET /api/github/users/TryUnder/repositories HTTP/1.1
    Host: localhost:8080
    Authorization: Bearer <your_github_api_token> (Optional)

### Example response
    [
    {
        "name": "DeTryRepo",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "master",
                "commit": {
                    "sha": "d5cd21ad542a40fe866b4a4466451786a05c8814"
                }
            }
        ]
    },
    {
        "name": "frontend_test",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "master",
                "commit": {
                    "sha": "462cf03a2655defbf609c9ede133bf1a6235c012"
                }
            }
        ]
    },
    {
        "name": "GithubApi_Java",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "issue-1-create-model",
                "commit": {
                    "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
                }
            },
            {
                "name": "issue-2-create-controller",
                "commit": {
                    "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
                }
            },
            {
                "name": "issue-3-create-service",
                "commit": {
                    "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
                }
            },
            {
                "name": "issue-4-create-tests",
                "commit": {
                    "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
                }
            },
            {
                "name": "main",
                "commit": {
                    "sha": "fc48fff2b3fa72dbb77cad13d6773d3ae2f30c58"
                }
            }
        ]
    },
    {
        "name": "JavaFX_UI_Learn",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "master",
                "commit": {
                    "sha": "4df9f6f16043d4ba57b0fa22a0d77aa6d3a1dcc4"
                }
            }
        ]
    },
    {
        "name": "Projekt_Scrabble_Studia",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "master",
                "commit": {
                    "sha": "eb1057cadfa16eeab207ddc31ef8a8a390bcd658"
                }
            }
        ]
    },
    {
        "name": "SeriesManager_Qt",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "main",
                "commit": {
                    "sha": "afb8236a209aeff4ae2f8a296058158db30587a0"
                }
            }
        ]
    },
    {
        "name": "Sudoku",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "main",
                "commit": {
                    "sha": "8de69c37256bd94646b46f9c6028547b20fdf87b"
                }
            }
        ]
    },
    {
        "name": "TryUndeR",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "main",
                "commit": {
                    "sha": "595c067c90b867e3b97ae50b06e344e11c81c6b1"
                }
            }
        ]
    },
    {
        "name": "ZarzadzaniePrzedsiebiorstwem",
        "owner": {
            "login": "TryUnder"
        },
        "branches": [
            {
                "name": "main",
                "commit": {
                    "sha": "ffaaed32d9b199e54a406d5d95acfb082ae4d280"
                }
            }
        ]
    }
    ]

## Get Repository Branches
    URL: `http://localhost:8080/api/github/users/{user}/repositories/{repository}/branches`
    METHOD: GET <br />
    Description: Fetches the branches for a specified repository of a given GitHub username. <br />
    Path parameters:
        - username GitHub username whose repository branches are to be fetched.
        - repository - Name of the repository
    Response:
        - 200 OK - A list of branches for the specified repository.
        - 404 Not Found - If the user or repository does not exist.
### Example request
    GET http://localhost:8080/api/github/users/TryUndeR/repositories/GithubApi_Java/branches HTTP/1.1
    Host: localhost:8080
    Authorization: Bearer <your_github_api_token> (Optional)

### Example response
    [
    {
        "name": "issue-1-create-model",
        "commit": {
            "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
        }
    },
    {
        "name": "issue-2-create-controller",
        "commit": {
            "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
        }
    },
    {
        "name": "issue-3-create-service",
        "commit": {
            "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
        }
    },
    {
        "name": "issue-4-create-tests",
        "commit": {
            "sha": "bc05ba46fe725e54150f61aaa2753f481a080d56"
        }
    },
    {
        "name": "main",
        "commit": {
            "sha": "fc48fff2b3fa72dbb77cad13d6773d3ae2f30c58"
        }
    }
    ]

# Testing

* The application uses JUnit for unit testing and Mockito for mock testing.
* Overall average code coverage generated by JoCoCo is 87%. <br />
![image](https://github.com/user-attachments/assets/ee0a7def-761c-44d8-bace-14fbf41fcab4)
 