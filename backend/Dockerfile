FROM ubuntu:latest
# Set the file maintainer (your name - the file's author)

ENV HOMEDIR=/home
ENV PROJECTDIR=/home/blog
ENV BACKENDDIR=/home/blog/backend

# Install basic apps
RUN apt-get update && apt-get install -y git emacs curl iputils-ping

    # Install python/django dependencies including python3-venv
RUN apt-get install -y python3-dev python3-pip python3-venv build-essential supervisor nginx libpq-dev uwsgi-plugin-python3 libcurl4-openssl-dev supervisor

# Create virtual environment
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Upgrade pip and setuptools in the virtual environment
RUN pip install -U pip setuptools
RUN pip install uwsgi

# Copy and Install requirements
# (before copying the rest of the code, so docker would cache them and not reinstall)
WORKDIR $BACKENDDIR
COPY requirements.txt .
RUN pip install -r requirements.txt

# Copy all project files	 
COPY . .

# Serve it with nginx/uwsgi    	 
# https://github.com/dockerfiles/django-uwsgi-nginx
# tutorial: https://uwsgi.readthedocs.org/en/latest/tutorials/Django_and_nginx.html	
RUN echo "daemon off;" >> /etc/nginx/nginx.conf    	 
COPY config/backend_nginx.conf /etc/nginx/sites-available/default
COPY config/supervisor.conf /etc/supervisor/conf.d
COPY config/uwsgi.ini $PROJECTDIR
COPY config/uwsgi_params $PROJECTDIR

# Migrate (not sure if it works)
CMD [ "python", "./manage.py migrate" ]            
# Start supervisor
CMD ["supervisord", "-n"]
