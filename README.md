# NovaDrift - LI0IOD1

---

![Project Build](https://img.shields.io/badge/build-passing-brightgreen)
![Test Coverage](https://img.shields.io/badge/coverage-95%25-green)
![License](https://img.shields.io/badge/license-MIT-blue)
![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-red)
![Rails Version](https://img.shields.io/badge/rails-7.1.3-blueviolet)
![Database](https://img.shields.io/badge/database-PostgreSQL-blue)
![Frontend](https://img.shields.io/badge/frontend-Stimulus.js-orange)
![Styling](https://img.shields.io/badge/styling-TailwindCSS-teal)
![Deployment](https://img.shields.io/badge/deployed-AWS%20ECS-ff69b4)
![Contributors](https://img.shields.io/github/contributors/NovaDrift-Team/LI0IOD1)
![GitHub Issues](https://img.shields.io/github/issues/NovaDrift-Team/LI0IOD1)
![GitHub Stars](https://img.shields.io/github/stars/NovaDrift-Team/LI0IOD1)

---

**Embark on Your Next Innovation. Together.**

NovaDrift is a revolutionary platform meticulously crafted to empower creative teams and individuals to transform visionary ideas into tangible realities. It's more than just a project management tool; it's a collaborative ecosystem designed to elevate your workflow, foster innovation, and streamline every phase of your creative journey, from ideation to deployment.

---

## About the Project

In today's fast-paced digital landscape, creative projects often suffer from fragmented communication, disjointed tools, and a lack of a unified workspace. Teams struggle to maintain momentum, track progress accurately, and ensure everyone is aligned with the overarching vision. NovaDrift (LI0IOD1) was born out of a deep understanding of these challenges.

Our mission is simple: to provide a seamless, intuitive, and powerful platform where creativity can flourish without technical or organizational bottlenecks. We believe that great ideas deserve a great environment to grow, and NovaDrift delivers precisely that. It's built for design studios, marketing agencies, software development teams, content creators, and any collaborative entity striving for excellence and innovation.

NovaDrift aggregates essential collaboration and project management functionalities into a single, elegant interface, ensuring that your team spends less time coordinating and more time creating. From secure real-time communication to robust asset management and insightful analytics, every feature is designed to enhance productivity and foster a truly collaborative spirit.

This project, internally identified as LI0IOD1, represents our commitment to leveraging cutting-edge web technologies to solve real-world problems for creative professionals. We are building a future where collaboration is effortless, projects are transparent, and innovation knows no bounds.

---

## Key Features

NovaDrift is packed with a comprehensive suite of features engineered to support every facet of your project lifecycle. Here's a detailed look at what makes NovaDrift stand out:

*   **Intelligent Project Dashboards:**
    *   **Customizable Views:** Choose between Kanban boards, list views, or calendar views to manage tasks, milestones, and deadlines in a way that best suits your team's workflow.
    *   **At-a-Glance Progress:** Visual progress indicators, burndown charts, and upcoming task highlights give you an instant overview of your project's health and potential bottlenecks.
    *   **Drag-and-Drop Task Management:** Easily reorder tasks, assignees, and update statuses with an intuitive drag-and-drop interface.

*   **Real-time Collaborative Workspaces:**
    *   **Integrated Team Chat:** Secure, real-time messaging directly within project workspaces, supporting text, emojis, and file sharing, eliminating the need for external communication tools.
    *   **Threaded Discussions:** Keep conversations organized and context-rich with threaded comments on tasks, documents, and assets.
    *   **Collaborative Document Editing:** (Planned for future release) Seamlessly edit documents with team members in real-time, tracking changes and versions.

*   **Robust Asset Management System:**
    *   **Centralized File Storage:** Securely upload, store, and organize all project-related files (documents, images, videos, audio, code snippets).
    *   **Rich Media Previews:** Instantly preview a wide array of file types directly within the browser, including high-resolution images, video clips, and PDFs.
    *   **Version Control:** Automatic version tracking for all uploaded assets, allowing easy rollback and comparison of previous iterations.
    *   **Tagging and Search:** Powerful tagging system and full-text search capabilities to quickly locate any file or asset, no matter how deep it's buried.

*   **Granular User & Team Management:**
    *   **Flexible Role-Based Access Control (RBAC):** Define custom roles (e.g., Administrator, Project Manager, Editor, Viewer) with specific permissions for different projects and functionalities.
    *   **Team Creation & Organization:** Easily create teams, assign members, and manage their access to multiple projects.
    *   **Secure Authentication:** Robust user authentication system with password hashing and multi-factor authentication (MFA) support.

*   **Automated Notification System:**
    *   **Customizable Alerts:** Receive instant notifications for critical project events such as task assignments, comments, deadline changes, or file uploads, configurable per user.
    *   **In-App & Email Notifications:** Choose how you receive alerts, ensuring you never miss an important update.
    *   **Daily/Weekly Digests:** Optional summary emails to keep stakeholders informed without overwhelming their inbox.

*   **Insightful Analytics & Reporting:**
    *   **Project Progress Reports:** Generate detailed reports on task completion rates, milestone adherence, and overall project velocity.
    *   **Team Performance Metrics:** Gain insights into individual and team productivity, identifying areas of strength and potential bottlenecks.
    *   **Custom Report Builder:** (Planned) Create bespoke reports tailored to specific project needs and stakeholder requirements.

*   **Extensible API (Coming Soon):**
    *   A well-documented RESTful API to allow third-party integrations and extend NovaDrift's capabilities with other tools in your ecosystem.

*   **Modern & Responsive User Interface:**
    *   **Intuitive Design:** A clean, minimalist, and highly intuitive user interface crafted for optimal user experience.
    *   **Responsive Layout:** Fully responsive design ensures a consistent and seamless experience across desktops, tablets, and mobile devices.
    *   **Accessibility First:** Designed with accessibility guidelines in mind to ensure NovaDrift is usable by everyone.

---

## Technology Stack

NovaDrift is built on a robust and modern technology stack, leveraging the power of Ruby on Rails for the backend and a dynamic frontend experience.

*   **Backend Framework:** Ruby on Rails 7.1.3
    *   **Language:** Ruby 3.2.2
    *   **Database:** PostgreSQL (for relational data storage)
    *   **Caching & Background Jobs:** Redis (for session management, action cable, and Sidekiq queues)
    *   **Background Processing:** Sidekiq (for asynchronous task execution like email notifications, heavy data processing, and asset compression)
    *   **Authentication:** Devise (for user management and authentication)
    *   **Authorization:** Pundit (for granular authorization policies)
    *   **File Uploads:** Active Storage with AWS S3 integration (for secure and scalable cloud storage of project assets)
    *   **Real-time Features:** Action Cable (for WebSocket-driven real-time chat and notifications)
    *   **Testing:** RSpec, Capybara, FactoryBot (for comprehensive unit, integration, and feature testing)

*   **Frontend Technologies:**
    *   **JavaScript Framework:** Stimulus.js (a modest JavaScript framework for enhanced interactivity with a Rails-centric approach)
    *   **CSS Framework:** Tailwind CSS (for highly customizable and utility-first styling)
    *   **HTML:** ERB Templates (for server-rendered views)
    *   **Bundler:** js-bundling (using ESBuild for fast JavaScript bundling)
    *   **Package Manager:** Yarn (for managing JavaScript dependencies)

*   **Deployment & Infrastructure:**
    *   **Containerization:** Docker & Docker Compose (for consistent development environments and streamlined deployment)
    *   **Cloud Platform:** AWS (EC2, ECS, S3, RDS, CloudWatch for robust and scalable production deployment)
    *   **Web Server:** Puma (default Rails application server)
    *   **Proxy/Load Balancer:** Nginx (in production, for serving static assets and proxying requests to Puma)

*   **Development Tools & Quality Assurance:**
    *   **Code Formatter/Linter:** RuboCop (for enforcing Ruby code style and best practices)
    *   **Environment Management:** dotenv-rails (for managing environment variables locally)
    *   **Dependency Management:** Bundler (for Ruby gems)
    *   **Version Control:** Git

---

## Installation

To get NovaDrift up and running on your local development machine, follow these detailed steps.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version 3.2.2 (We recommend using `rbenv` or `RVM` for managing Ruby versions.)
*   **Ruby on Rails:** Version 7.1.3
*   **PostgreSQL:** Version 14 or higher
*   **Node.js:** Version 18.x or higher
*   **Yarn:** Version 1.22 or higher (preferred JavaScript package manager)
*   **Git:** Latest version

### Step-by-Step Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/NovaDrift-Team/LI0IOD1.git
    cd LI0IOD1
    ```

2.  **Install Ruby Dependencies:**
    ```bash
    bundle install
    ```
    This command reads the `Gemfile` and installs all the required Ruby gems.

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    ```
    This command reads the `package.json` file and installs all the required JavaScript packages.

4.  **Database Setup:**
    NovaDrift uses PostgreSQL. Ensure your PostgreSQL server is running.

    *   **Configure Database Credentials:**
        Create a `config/database.yml` file if it doesn't exist, or modify the existing one to match your local PostgreSQL setup. A common development configuration looks like this:

        ```yaml
        # config/database.yml
        development:
          adapter: postgresql
          encoding: unicode
          database: novadrift_development
          pool: 5
          username: your_username # e.g., postgres
          password: your_password # your postgres password
          host: localhost

        test:
          adapter: postgresql
          encoding: unicode
          database: novadrift_test
          pool: 5
          username: your_username
          password: your_password
          host: localhost
        ```
        Replace `your_username` and `your_password` with your actual PostgreSQL credentials.

    *   **Create, Migrate, and Seed the Database:**
        ```bash
        rails db:create    # Creates the development and test databases
        rails db:migrate   # Runs all pending migrations to set up the database schema
        rails db:seed      # Populates the database with initial data (e.g., default user, sample projects)
        ```

5.  **Environment Variables:**
    NovaDrift uses environment variables for sensitive data (e.g., API keys, secret keys, AWS credentials).
    Create a `.env` file in the root directory of the project based on the provided `.env.example`:

    ```bash
    cp .env.example .env
    ```
    Open `.env` and fill in the necessary values. **Crucially, generate a new `SECRET_KEY_BASE`:**
    ```bash
    rails secret
    ```
    Copy the output and paste it as the value for `SECRET_KEY_BASE` in your `.env` file.
    If you're using AWS S3 for Active Storage, you'll need to configure your AWS credentials (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME`). For local development, you can configure Active Storage to use local disk storage in `config/storage.yml` if you prefer not to set up S3 immediately.

6.  **Run Background Jobs (Sidekiq):**
    NovaDrift uses Sidekiq for processing background tasks. In a separate terminal window, start Sidekiq:
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    Ensure your Redis server is running as Sidekiq depends on it.

7.  **Start the Rails Server:**
    In another terminal window, start the Rails development server:
    ```bash
    rails s
    ```
    The application should now be accessible in your web browser at `http://localhost:3000`.

### Running Tests

To ensure everything is working correctly and to verify changes, you can run the test suite:

```bash
bundle exec rspec
```

To run a specific test file:
```bash
bundle exec rspec spec/models/user_spec.rb
```

---

## Usage

Once NovaDrift is installed and running, navigate to `http://localhost:3000` in your web browser.

1.  **Sign Up / Log In:** If you ran `rails db:seed`, there might be a default admin user (check `db/seeds.rb` for credentials). Otherwise, sign up for a new account.
2.  **Create a New Project:** From your dashboard, you can initiate a new project, give it a name, description, and invite initial team members.
3.  **Manage Tasks:** Within a project, navigate to the "Tasks" section to create, assign, and track tasks using the Kanban board or list view.
4.  **Collaborate:** Use the integrated chat to communicate with your team members in real-time. Add comments to tasks and files.
5.  **Upload Assets:** Utilize the "Files" section to upload and manage all project-related documents and media.
6.  **Explore Features:** Spend time exploring the various dashboards, settings, and reporting tools to familiarize yourself with NovaDrift's capabilities.

---

## Contributing

We welcome and encourage contributions from the community to make NovaDrift even better! Whether it's reporting bugs, suggesting new features, improving documentation, or submitting code, your input is invaluable.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `NovaDrift-Team/LI0IOD1` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/YourGitHubUsername/LI0IOD1.git
    cd LI0IOD1
    ```
3.  **Create a Feature Branch:** Always work on a new branch for your feature or bug fix. Choose a descriptive name.
    ```bash
    git checkout -b feature/your-feature-name-or-fix/issue-number
    ```
    For example: `git checkout -b feature/add-dark-mode` or `git checkout -b fix/login-bug-42`
4.  **Make Your Changes:** Implement your feature, fix the bug, or improve documentation.
    *   **Follow Style Guidelines:** Ensure your Ruby code adheres to the `.rubocop.yml` standards. Run `bundle exec rubocop` before committing.
    *   **Write Tests:** For every new feature or bug fix, corresponding tests should be written using RSpec. This ensures code quality and prevents regressions.
    *   **Update Documentation:** If your changes affect existing functionality or introduce new ones, please update the relevant documentation.
5.  **Run Tests and Linters:** Before committing, ensure all tests pass and your code is clean:
    ```bash
    bundle exec rspec
    bundle exec rubocop
    ```
6.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages. We recommend using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for better commit history readability.
    ```bash
    git add .
    git commit -m "feat: Add user profile editing functionality"
    ```
    or
    ```bash
    git commit -m "fix: Resolve issue with task sorting on Kanban board"
    ```
7.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-feature-name-or-fix/issue-number
    ```
8.  **Open a Pull Request (PR):**
    *   Go to your forked repository on GitHub and click the "Compare & pull request" button.
    *   Provide a detailed description of your changes, why they are needed, and any relevant screenshots or steps to reproduce the issue (if it's a bug fix).
    *   Reference any related issues (e.g., `Closes #123`, `Fixes #456`).
    *   Ensure your PR targets the `main` branch of the `NovaDrift-Team/LI0IOD1` repository.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms.

### Issue Reporting

Found a bug? Have a feature request? Please open an issue on the [GitHub Issues page](https://github.com/NovaDrift-Team/LI0IOD1/issues).
When reporting a bug, provide detailed steps to reproduce, expected behavior, and actual behavior. For feature requests, describe the problem it solves and how it would enhance the user experience.

---

## Roadmap

NovaDrift is a continuously evolving platform. Here are some key areas we plan to explore and implement in future releases:

*   **Version 1.0 (Current/Near-term Focus):**
    *   Refinement of existing features, performance optimizations, and comprehensive test coverage.
    *   Enhanced UI/UX for all modules.
    *   Strengthening security protocols and audit logs.
    *   Robust error handling and user feedback mechanisms.

*   **Version 1.x (Mid-term Enhancements):**
    *   **Extensible RESTful API:** Publicly available and well-documented API for integrations.
    *   **Customizable Workflows:** Allow users to define custom task statuses and project workflows.
    *   **Time Tracking:** Integrated time tracking for tasks and projects.
    *   **Budget Management:** Basic financial tracking for project expenditures.
    *   **Advanced Reporting:** More detailed and customizable analytics dashboards.
    *   **User @mentions & Hashtags:** Enhance in-app communication and content organization.

*   **Version 2.0 (Long-term Vision):**
    *   **AI-Powered Insights:** Leveraging machine learning for predictive project analytics, risk assessment, and smart task suggestions.
    *   **Mobile Applications:** Native iOS and Android applications for on-the-go project management.
    *   **Third-Party Integrations:** Seamless integration with popular tools like Google Drive, Slack, GitHub, Figma, etc.
    *   **White-labeling Options:** For enterprise clients.
    *   **Advanced Collaborative Document Editing:** Real-time co-editing akin to Google Docs.

---

## License

The NovaDrift project is open-source and released under the [MIT License](LICENSE.md).

---

## Contact

Have questions, suggestions, or just want to connect?

*   **Email:** support@novadrift.com (placeholder)
*   **GitHub Issues:** [NovaDrift-Team/LI0IOD1 Issues](https://github.com/NovaDrift-Team/LI0IOD1/issues)
*   **Website:** [www.novadrift.com](https://www.novadrift.com) (Coming soon)

---

## Acknowledgements

We extend our sincere gratitude to:

*   The Ruby on Rails core team and community for building such an incredible framework.
*   The creators and maintainers of all the open-source libraries and tools NovaDrift utilizes.
*   All early testers, contributors, and dreamers who believe in a better way to collaborate.
*   Special thanks to the tireless efforts of the **LI0IOD1 Development Team** for bringing this vision to life.

---