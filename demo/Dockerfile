FROM pangeo/pangeo-notebook:latest

ADD environment.yml .
RUN mamba install --yes -c conda-forge -n ${CONDA_ENV} -f environment.yml \
    && mamba clean -yaf
