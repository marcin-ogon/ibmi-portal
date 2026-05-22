# IBM i Polish Community Portal (ibmi.pl)

## About

A modern community portal for the IBM i Polish community, built to facilitate networking, knowledge sharing, and community engagement.

## Features

- **Event Listings**: Browse and manage upcoming IBM i community events
- **Member Profiles**: Connect with other members of the Polish IBM i community
- **Community Features**: News, discussions, and resource sharing
- **Responsive Design**: Mobile-friendly interface for seamless access

## Tech Stack

- **Frontend**: Next.js, React, TypeScript
- **Styling**: Tailwind CSS
- **Backend**: Node.js/API Routes
- **Database**: PostgreSQL (recommended)
- **Deployment**: Azure App Service / Container Apps

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/marcin-ogon/ibmi-portal.git
cd ibmi-portal

# Install dependencies
npm install

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Development

```bash
# Build for production
npm run build

# Run production server
npm run start

# Run linting
npm run lint

# Format code
npm run format
```

## Project Structure

```
ibmi-portal/
├── app/                    # Next.js app directory
│   ├── components/        # Reusable React components
│   ├── pages/            # Application pages
│   └── api/              # API routes
├── public/               # Static files
├── styles/              # Global styles
├── lib/                 # Utilities and helpers
├── types/               # TypeScript type definitions
└── infrastructure/      # Infrastructure as Code (Bicep/Terraform)
```

## Environment Variables

Create a `.env.local` file in the project root:

```
NEXT_PUBLIC_API_URL=http://localhost:3000
DATABASE_URL=postgresql://user:password@localhost:5432/ibmi_portal
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see LICENSE file for details

## Contact & Community

- Website: https://ibmi.pl
- GitHub Issues: Report bugs or request features

---

**Built by the IBM i Polish Community** 🇵🇱
