        Sample State

        {
          entities: {
            projects: {
              1: {
                id: 1,
                title: "Project Title",
                author_id: 2,
                category: "Games",
                money_raised: 9000,
                main_image_url: "....jpg",
                extra_image_url: "....jpg",
                description: "...description",
                goal: 11000,
                backers: 121
              },
              2: {
                id: 2,
                title: "Project Title",
                author_id: 1,
                category: "Games",
                money_raised: 9000,
                main_image_url: "....jpg",
                extra_image_url: "....jpg",
                description: "...description",
                goal: 110100,
                backers: 221
              },
            },
            users: {
              1: {
                id: 1,
                username: "username",
                email: "name@email.com",
                img_url: "....jpg",
              }
              2: {
                id: 2,
                username: "username",
                email: "name@email.com",
                img_url: "....jpg",
              },
              3: {
                id: 3,
                username: "author username",
                email: "name@email.com",
                img_url: "....jpg",
              }
            },
            rewards: {
              5: {
                  project_id: 1,
                  amount: 15,
                  reward_title: "...title",
                  reward_description: "...description"
                  },
              6: {
                  project_id: 2,
                  amount: 100,
                  reward_title: "...title",
                  reward_description: "...description"
                  }
            }
          },
          ui: {
            loading: true/false
          },
          errors: {
            login: ["Incorrect username/password combination"],
            projectForm: ["Must fill out all project details"]
          },
          session: {
            currentUser: {
                id: 1,
                username: "username",
                email: "name@email.com",
                img_url: "....jpg",
            }
          }
        }
