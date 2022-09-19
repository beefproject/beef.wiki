# Troubleshooting page
## Things to check

'Can you access the internet from the machine running BeEF'

'When running BeEF, what is the output of the commandline?'

'Have you looked through the Wiki and Issues looking for a similar solution?'


## Common Issues


### 'Bundle install doesn't work'
Run bundle install to install missing gems but if it doesn't work.
Try to remove Gemfile.lock and install gems manually.
Run
    cd /path/to/beef 
    gem install bundler 
    bundle install  `

If you receive the error: `An error occurred while installing XXXX (x.x.x), and Bundler cannot continue.`
Run

    gem install XXXX

# When creating an Issue in github

'Please clearly state the problem you're having and provide logs or screenshots to demonstrate.'