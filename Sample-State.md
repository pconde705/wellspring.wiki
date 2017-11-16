Sample State

        {
          entities: {
            Projects: {
              1: {
                id: 1,
                title: "build the statue of liberty with shrimp",
                body: "About this project..."
                pledge: $30000
                author_id: 11,
                backers: 12,
              },
              2: {
                id: 2,
                title: "create a front-end framework that only uses Ruby",
                body: "About this project..."
                pledge: $60000000
                author_id: 25,
                backers: 45,
              },
              3: {
                id: 3,
                title: "help me build a real hover board",
                body: "About this project..."
                pledge: $260
                author_id: 25,
                backers: 16,
              }
            },
            users: {
              11: {
                id: 11,
                creator: "liberty studio",
              }
              23: {
                id: 23,
                creator: "App Academy Graduates",
              },
              25: {
                id: 25,
                creator: "Isaac Clarke",
              }
            }
          },
          ui: {
            loading: true/false
          },
          errors: {
            login: ["Incorrect username/password combination"],
            ProjectForm: ["Project title cannot be blank", "Project body cannot be blank", "Project pledge cannot be blank"],
          },
        }
