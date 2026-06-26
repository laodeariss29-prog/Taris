src/routes/index.tsx
          </div>
        </section>
        <section id="directory" className="border-t border-border/60">
          <div className="mx-auto max-w-6xl px-6 py-20">
            <div className="flex flex-col items-start justify-between gap-6 md:flex-row md:items-end">
              <div>
                <h2 className="text-3xl font-bold tracking-tight md:text-4xl">Free RDP providers</h2>
                <p className="mt-2 max-w-xl text-muted-foreground">
                  Browse trusted providers offering free remote desktops. Filter by region to find one close to you.
                </p>
              </div>
              <div className="w-full md:w-64">
                <label className="mb-2 block text-xs font-medium text-muted-foreground">Filter by region</label>
                <Select value={region} onValueChange={(v) => setRegion(v as typeof region)}>
                  <SelectTrigger>
                    <SelectValue />
                  </SelectTrigger>
                  <SelectContent>
                    {REGIONS.map((r) => (
                      <SelectItem key={r} value={r}>{r}</SelectItem>
                    ))}
                  </SelectContent>
                </Select>
              </div>
            </div>
            <div className="mt-10 grid gap-4 md:grid-cols-2 lg:grid-cols-3">
              {filtered.map((p) => (
                <div key={p.name} className="flex flex-col rounded-lg border border-border bg-background p-5">
                  <div className="flex items-start justify-between">
                    <h3 className="font-semibold">{p.name}</h3>
                    <span className="rounded-full border border-border bg-muted px-2 py-0.5 text-xs text-muted-foreground">
                      {p.region}
                    </span>
                  </div>
                  <div className="mt-3 flex items-center gap-2 text-sm text-muted-foreground">
                    <MapPin className="h-4 w-4" />
                    {p.country}
                  </div>
                  <dl className="mt-4 space-y-1 text-sm">
                    <div className="flex justify-between">
                      <dt className="text-muted-foreground">OS</dt>
                      <dd>{p.os}</dd>
                    </div>
                    <div className="flex justify-between">
                      <dt className="text-muted-foreground">Free session</dt>
                      <dd>{p.duration}</dd>
                    </div>
                  </dl>
                  <Button asChild variant="outline" size="sm" className="mt-5">
                    <a href={p.url} target="_blank" rel="noreferrer">
                      Visit <ExternalLink className="h-3 w-3" />
                    </a>
                  </Button>
                </div>
              ))}
            </div>
            {filtered.length === 0 && (
              <p className="mt-10 text-center text-sm text-muted-foreground">
                No providers found in this region yet.
              </p>
            )}
          </div>
        </section>
        <section id="pricing" className="mx-auto max-w-3xl px-6 py-24 text-center">
          <h2 className="text-3xl font-bold tracking-tight md:text-4xl">Everything you need, free</h2>
          <ul className="mx-auto mt-8 max-w-md space-y-3 text-left">
